# check_cert2.py

```python
#!/usr/bin/env python3
"""check_cert2.py: check_cert.py extended to certificates with multi-insertion lines and import cuts.

Written for this run from the definitions only; it imports no solver library and shares no code with cegar2.py or
verify.py. It (1) validates every line of the certificate, (2) writes one SMT-LIB 2 file (logic QF_LRA) whose
unsatisfiability is the claim, and (3) optionally runs a solver binary on it.

usage: [CHECK_IMPORT=1] check_cert2.py TYPES PINS CLAUSEFILE OUT.smt2 [SOLVER_COMMAND...]
  TYPES  sizes of the agent types, e.g. 2,2 (agents of one type share a cost row); 4 agents, 9 chores
  PINS   for each type, the chore that is a cheapest chore of that type, e.g. 0,1 (pinned chores are 0..p-1)

The formula. Unknowns x_t_e = cost of chore e for type t.
  (F1) x_t_e >= 0 and sum_e x_t_e = 1 for every type t          (rows scaled; a positive row has a positive sum)
  (F2) x_t_PINS[t] <= x_t_e for all e                           (the pinned chore is a cheapest chore of type t)
  (F3) x_0_e <= x_0_(e+1) for consecutive unpinned chores e     (unpinned chores sorted by type 0)
  (F4) if types t, t+1 have equal size and their pins are different chores each pinned by one type only, or the
       same chore: x_t_PINS[t] <= x_(t+1)_PINS[t+1]             (the two types may be swapped)
  (F5) for every line "full B0;B1;B2;B3": the allocation (B0..B3) of all 9 chores is NOT EFX:
       OR over agents i, chores e in B_i, agents j != i of   cost_i(B_i - e) > cost_i(B_j)
  (F6) for every line "lemma-E B0;B1;B2;B3": (B0..B3) is an allocation of the 8 chores other than E in which an
       agent whose type is pinned to E holds at most one chore, and it is NOT EFX (same disjunction, on 8 chores).
  (F6') for every line "lemma2-E1.E2[.E3] B0;..;B3": the chores E1, E2 (, E3) are pairwise different, (B0..B3) is an
       allocation of the other chores in which, for each Ek, an agent whose type is pinned to Ek holds at most one
       chore, and it is NOT EFX (proof.md, Lemma 2 applied once per removed chore).
  (F7) with CHECK_IMPORT=1, the import cuts: for every set B of t agents (t = 1, 2, 3), every agent i of the
       complement A with pinned chore e (or no such agent: e absent), and every set S of 4 - t chores (not e):
       OR over q in B, x in S of   t * cost_q(x) + cost_q(S) [+ cost_q(e)] < 1.
       (If it fails, the agents of A take the chores of S, one each, and B takes an EFX allocation of the rest,
       which exists by the theorems for 1, 2, 3 agents; see proof.md, Lemma 4.)
unsat means: no cost matrix satisfies (F1)-(F7). (F5) holds in every instance without an EFX allocation by
definition; (F6) holds in such an instance by the singleton-insertion lemma (proof.md, Lemma 2); (F1)-(F4) are the
canonical form (proof.md, Section 3). So unsat proves that every instance of the shape has an EFX allocation.
"""
import subprocess
import sys
import time

N, M = 4, 9


def main():
    sizes = [int(x) for x in sys.argv[1].split(",")]
    pins = [int(x) for x in sys.argv[2].split(",")]
    path, out = sys.argv[3], sys.argv[4]
    solver = sys.argv[5:]
    T = len(sizes)
    assert sum(sizes) == N and len(pins) == T
    typ = [t for t in range(T) for _ in range(sizes[t])]
    npin = len(set(pins))
    assert sorted(set(pins)) == list(range(npin))

    def var(t, e):
        return "x_%d_%d" % (t, e)

    def total(t, chores):
        chores = list(chores)
        if not chores:
            return "0.0"
        if len(chores) == 1:
            return var(t, chores[0])
        return "(+ %s)" % " ".join(var(t, e) for e in chores)

    lines = ["(set-logic QF_LRA)"]
    for t in range(T):
        for e in range(M):
            lines.append("(declare-fun %s () Real)" % var(t, e))
    for t in range(T):
        for e in range(M):
            lines.append("(assert (>= %s 0.0))" % var(t, e))                       # F1
        lines.append("(assert (= %s 1.0))" % total(t, range(M)))                   # F1
        for e in range(M):
            if e != pins[t]:
                lines.append("(assert (<= %s %s))" % (var(t, pins[t]), var(t, e)))  # F2
    for e in range(npin, M - 1):
        lines.append("(assert (<= %s %s))" % (var(0, e), var(0, e + 1)))           # F3
    for t in range(T - 1):                                                         # F4
        same = pins[t] == pins[t + 1]
        alone = pins.count(pins[t]) == 1 and pins.count(pins[t + 1]) == 1
        if sizes[t] == sizes[t + 1] and (same or alone):
            lines.append("(assert (<= %s %s))" % (var(t, pins[t]), var(t + 1, pins[t + 1])))

    def not_efx(bund):
        lits = []
        for i in range(N):
            for e in bund[i]:
                rest = [x for x in bund[i] if x != e]
                for j in range(N):
                    if j != i:
                        lits.append("(> %s %s)" % (total(typ[i], rest), total(typ[i], bund[j])))
        if not lits:
            return "false"
        return lits[0] if len(lits) == 1 else "(or %s)" % " ".join(lits)

    nfull = nlem = 0
    seen = set()
    for raw in open(path):
        raw = raw.strip()
        if not raw:
            continue
        tag, body = raw.split()
        parts = body.split(";")
        assert len(parts) == N, raw
        bund = [tuple(int(x) for x in p.split(",")) if p else () for p in parts]
        got = sorted(e for b in bund for e in b)
        if tag == "full":
            assert got == list(range(M)), raw                       # every chore exactly once
            nfull += 1
        elif tag.startswith("lemma-"):
            E = int(tag[len("lemma-"):])
            assert got == [e for e in range(M) if e != E], raw       # every chore but E exactly once
            assert any(pins[typ[i]] == E and len(bund[i]) <= 1 for i in range(N)), raw
            nlem += 1
        elif tag.startswith("lemma2-"):
            Es = [int(x) for x in tag[len("lemma2-"):].split(".")]
            assert len(Es) >= 2 and len(set(Es)) == len(Es), raw
            assert got == [e for e in range(M) if e not in Es], raw
            for E in Es:
                assert any(pins[typ[i]] == E and len(bund[i]) <= 1 for i in range(N)), raw
            nlem += 1
        else:
            raise SystemExit("unknown line: " + raw)
        seen.add(raw)
        lines.append("(assert %s)" % not_efx(bund))
    ncut = 0
    import itertools
    import os
    if os.environ.get("CHECK_IMPORT") == "1":
        for t in (1, 2, 3):
            g = N - t
            for B in itertools.combinations(range(N), t):
                A = [a for a in range(N) if a not in B]
                for i in [None] + A:
                    e = None if i is None else pins[typ[i]]
                    pool = [x for x in range(M) if x != e]
                    # the rest R = pool - S has len(pool) - g chores for t agents: a known case when
                    # t <= 2, or t = 3 and at most 8 chores
                    assert t <= 2 or len(pool) - g <= 8
                    for S in itertools.combinations(pool, g):
                        lits = []
                        for q in B:
                            base = [var(typ[q], x) for x in S] + ([var(typ[q], e)] if e is not None else [])
                            for x in S:
                                lits.append("(< (+ (* %d.0 %s) %s) 1.0)" % (t, var(typ[q], x), " ".join(base)))
                        lines.append("(assert (or %s))" % " ".join(lits) if len(lits) > 1 else "(assert %s)" % lits[0])
                        ncut += 1
    print("CHECK_CERT import cuts=%d" % ncut, flush=True)
    lines.append("(check-sat)")
    with open(out, "w") as f:
        f.write("\n".join(lines) + "\n")
    print("CHECK_CERT wrote %s: types=%s pins=%s full=%d lemma=%d distinct_lines=%d" % (
        out, sys.argv[1], sys.argv[2], nfull, nlem, len(seen)), flush=True)
    if solver:
        t0 = time.time()
        res = subprocess.run(solver + [out], capture_output=True, text=True)
        ans = res.stdout.strip().split("\n")[-1] if res.stdout.strip() else "(no output) " + res.stderr.strip()[:200]
        print("CHECK_CERT solver=%s answer=%s seconds=%.0f" % (" ".join(solver), ans, time.time() - t0), flush=True)


main()
```
