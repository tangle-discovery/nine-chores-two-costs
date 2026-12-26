# slp.py

```python
#!/usr/bin/env python3
"""slp.py: local search for an additive chores instance with no EFX allocation (heuristic, floats).

f(C) = max over allocations X of slack_X(C), slack_X(C) = min over agents i (nonempty X_i) and j != i of
c_i(X_j) - (c_i(X_i) - min_{e in X_i} c_i(e)).  X is EFX iff slack_X >= 0.  C has no EFX allocation iff f(C) < 0.
Rows are normalized to sum 1.  Sequential linear programming: keep a working set of the allocations with the
largest slack, fix for each its currently most violated literal, minimize the largest literal value in a trust
region, repeat.  Any hit is only a candidate; it is re-decided exactly by other programs.

usage: slp.py N M TYPES SEED RESTARTS ITERS OUT [init.json]
"""
import json
import sys
import time

import numpy as np
from scipy.optimize import linprog

N, M = int(sys.argv[1]), int(sys.argv[2])
sizes = [int(x) for x in sys.argv[3].split(",")]
seed, restarts, iters, out = int(sys.argv[4]), int(sys.argv[5]), int(sys.argv[6]), sys.argv[7]
init = json.load(open(sys.argv[8])) if len(sys.argv) > 8 else None
T = len(sizes)
typ = [t for t in range(T) for _ in range(sizes[t])]
rng = np.random.default_rng(seed)
NA = N ** M
FULL = (1 << M) - 1

# masks[a, i] = bundle of agent i in allocation a
digits = np.zeros((NA, M), dtype=np.int8)
a = np.arange(NA)
for e in range(M):
    digits[:, e] = a % N
    a = a // N
masks = np.zeros((NA, N), dtype=np.int32)
for e in range(M):
    for i in range(N):
        masks[:, i] |= ((digits[:, e] == i).astype(np.int32) << e)
# symmetry: keep one allocation per orbit of agents of equal type (bundles of a type in increasing mask order)
keep = np.ones(NA, dtype=bool)
pos = 0
for t in range(T):
    for k in range(sizes[t] - 1):
        keep &= masks[:, pos + k] <= masks[:, pos + k + 1]
    pos += sizes[t]
# an allocation with an empty bundle is EFX only if every bundle has at most one chore: impossible for M > N
keep &= (masks > 0).all(axis=1)
masks = masks[keep]
NA = len(masks)
bits = np.array([[(m >> e) & 1 for e in range(M)] for m in range(1 << M)], dtype=np.float64)  # (2^M, M)
pairs = [(i, j) for i in range(N) for j in range(N) if j != i]


def tables(C):
    cost = bits @ C.T                      # (2^M, T)
    big = np.where(bits[:, :, None] > 0, C.T[None, :, :], np.inf)   # (2^M, M, T)
    mn = big.min(axis=1)
    mn[0, :] = 0.0
    arg = big.argmin(axis=1)
    return cost, cost - mn, arg


def evaluate(C):
    cost, res, arg = tables(C)
    sl = np.full(NA, np.inf)
    who = np.zeros(NA, dtype=np.int8)
    for k, (i, j) in enumerate(pairs):
        v = cost[masks[:, j], typ[i]] - res[masks[:, i], typ[i]]
        better = v < sl
        sl = np.where(better, v, sl)
        who = np.where(better, k, who)
    return sl, who, arg


def literal_row(C, arg, alloc, k):
    """coefficients (T*M) of the literal value c_i(X_j) - c_i(X_i) + c_i(e*) for pair k"""
    i, j = pairs[k]
    t = typ[i]
    row = np.zeros(T * M)
    mi, mj = int(masks[alloc, i]), int(masks[alloc, j])
    for e in range(M):
        if (mj >> e) & 1:
            row[t * M + e] += 1.0
        if (mi >> e) & 1:
            row[t * M + e] -= 1.0
    row[t * M + int(arg[mi, t])] += 1.0
    return row


def search(C, iters, tag):
    rho = 0.05
    work = {}
    best = (np.inf, None)
    f_prev = None
    for it in range(iters):
        sl, who, arg = evaluate(C)
        f = sl.max()
        if f < best[0]:
            best = (f, C.copy())
        if f < -1e-7:
            return f, C, it
        top = np.argpartition(-sl, min(600, NA - 1))[:600]
        for x in top:
            work[int(x)] = int(who[x])
        # drop stale members that are far from binding
        if len(work) > 4000:
            keys = sorted(work, key=lambda x: -sl[x])[:2500]
            work = {x: int(who[x]) for x in keys}
        else:
            for x in list(work):
                work[x] = int(who[x])
        A = np.zeros((len(work), T * M + 1))
        for r, (x, k) in enumerate(work.items()):
            A[r, :T * M] = literal_row(C, arg, x, k)
            A[r, T * M] = -1.0
        cvec = np.zeros(T * M + 1)
        cvec[-1] = 1.0
        Aeq = np.zeros((T, T * M + 1))
        for t in range(T):
            Aeq[t, t * M:(t + 1) * M] = 1.0
        x0 = C.flatten()
        lo = np.maximum(x0 - rho, 1e-4)
        hi = np.minimum(x0 + rho, 1.0)
        bounds = [(lo[q], hi[q]) for q in range(T * M)] + [(None, None)]
        res_ = linprog(cvec, A_ub=A, b_ub=np.zeros(len(work)), A_eq=Aeq, b_eq=np.ones(T), bounds=bounds, method="highs")
        if res_.status != 0:
            rho *= 0.5
            if rho < 1e-6:
                break
            continue
        Cn = res_.x[:T * M].reshape(T, M)
        fn = evaluate(Cn)[0].max()
        if fn < f - 1e-12:
            C = Cn
            rho = min(rho * 1.5, 0.2)
        else:
            rho *= 0.5
            if rho < 1e-7:
                break
    return best[0], best[1], iters


def main():
    t0 = time.time()
    hits = 0
    with open(out, "a") as fo:
        for r in range(restarts):
            if init is not None and r < len(init):
                C = np.array(init[r], dtype=float)
            else:
                mode = rng.integers(0, 3)
                if mode == 0:
                    C = rng.random((T, M))
                elif mode == 1:
                    C = rng.random((T, M)) ** 3
                else:
                    C = np.exp(rng.normal(0, 1.5, (T, M)))
            C = np.maximum(C, 1e-6)
            C = C / C.sum(axis=1, keepdims=True)
            f, Cb, it = search(C, iters, r)
            line = {"restart": r, "f": float(f), "iters": int(it), "C": [[float(v) for v in row] for row in Cb],
                    "seconds": round(time.time() - t0, 1)}
            fo.write(json.dumps(line) + "\n")
            fo.flush()
            if f < -1e-7:
                hits += 1
            print("restart %d f=%.6g iters=%d t=%.0fs%s" % (r, f, it, time.time() - t0, "  HIT" if f < -1e-7 else ""), flush=True)
    print("DONE restarts=%d hits=%d" % (restarts, hits), flush=True)


main()
```
