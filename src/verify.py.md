# verify.py

```python
#!/usr/bin/env python3
"""verify.py: re-check a certificate written by cegar2.py.
Second encoding: shares no clause code with cegar2.py and keeps every literal of every clause.

usage: verify.py N M TYPES PINS CLAUSEFILE MODE [SMT2OUT]
  MODE  full          only the allocation clauses ("full" lines of the file)
        full+lemma    also the singleton-insertion clauses ("lemma-e" lines)
        full+lemma+import   also the cuts that import the theorems for fewer agents

The formula, over the costs c[t][e] of the agent types (rows) and chores (columns):
  (1) c >= 0 and every row sums to 1;
  (2) PINS: chore PINS[t] has the least cost in row t;
  (3) the unpinned chores are in nondecreasing order of row 0 (all chores when PINS is "none");
  (4) for consecutive types t, t+1 of equal size whose pinned chores are the same chore, or are each pinned by
      that type only: c[t][PINS[t]] <= c[t+1][PINS[t+1]];
  (5) for each listed allocation X of all chores: X is not EFX, i.e. for some agent i, chore e in X_i and
      other agent j:  c_i(X_i - e) > c_i(X_j);
  (6) lemma lines "lemma-e": the listed allocation of M - e is not EFX on M - e;
  (7) import cuts, see cegar2.py.
The script checks that each listed line is an allocation of the right chore set, that in each lemma line an agent
whose type is pinned to e holds at most one chore, and reports the solver's answer. "unsat" means: no cost matrix
in this canonical form makes all the listed allocations fail, so every instance of the shape has an EFX allocation
(given the hand arguments for (2)-(4), (6), (7)).
"""
import itertools
import sys
import time

import z3


def main():
    N, M = int(sys.argv[1]), int(sys.argv[2])
    sizes = [int(x) for x in sys.argv[3].split(",")]
    pins = None if sys.argv[4] == "none" else [int(x) for x in sys.argv[4].split(",")]
    path, mode = sys.argv[5], sys.argv[6]
    out = sys.argv[7] if len(sys.argv) > 7 else None
    use_lemma, use_import = "lemma" in mode, "import" in mode
    T = len(sizes)
    assert sum(sizes) == N
    typ = []
    for t in range(T):
        typ += [t] * sizes[t]
    c = [[z3.Real("x_%d_%d" % (t, e)) for e in range(M)] for t in range(T)]
    F = []
    for t in range(T):
        F += [c[t][e] >= 0 for e in range(M)]
        F.append(z3.Sum(c[t]) == 1)
    first_free = 0
    if pins is not None:
        first_free = len(set(pins))
        assert sorted(set(pins)) == list(range(first_free))
        for t in range(T):
            F += [c[t][pins[t]] <= c[t][e] for e in range(M) if e != pins[t]]
        for t in range(T - 1):
            same = pins[t] == pins[t + 1]
            alone = pins.count(pins[t]) == 1 and pins.count(pins[t + 1]) == 1
            if sizes[t] == sizes[t + 1] and (same or alone):
                F.append(c[t][pins[t]] <= c[t + 1][pins[t + 1]])
    F += [c[0][e] <= c[0][e + 1] for e in range(first_free, M - 1)]
    # (8) VERIFY_CUBE: the cube of a case split, comma-separated "t:e<=f" or "t:e>f" (cost of chore e against
    # chore f in row t); the cubes of one case must take every sign pattern of the same comparisons
    import os
    import re
    cube = os.environ.get("VERIFY_CUBE", "")
    for lit in cube.split(",") if cube else []:
        mt = re.fullmatch(r"(\d+):(\d+)(<=|>)(\d+)", lit)
        assert mt, lit
        t_, e_, f_ = int(mt.group(1)), int(mt.group(2)), int(mt.group(4))
        F.append(c[t_][e_] <= c[t_][f_] if mt.group(3) == "<=" else c[t_][e_] > c[t_][f_])

    def cost(t, chores):
        # a one-term sum is written as the term itself: cvc5 rejects "(+ x)"
        if not chores:
            return z3.RealVal(0)
        if len(chores) == 1:
            return c[t][chores[0]]
        return z3.Sum([c[t][e] for e in chores])

    def not_efx(bund):
        lits = []
        for i in range(N):
            for e in bund[i]:
                rest = [x for x in bund[i] if x != e]
                for j in range(N):
                    if j != i:
                        lits.append(cost(typ[i], rest) > cost(typ[i], bund[j]))
        return z3.Or(lits) if lits else z3.BoolVal(False)

    nfull = nlem = 0
    for line in open(path):
        tag, body = line.split()[0], line.split()[1] if len(line.split()) > 1 else ""
        bund = [tuple(int(x) for x in b.split(",")) if b else () for b in body.split(";")]
        assert len(bund) == N
        got = sorted(e for b in bund for e in b)
        if tag == "full":
            assert got == list(range(M)), line
            F.append(not_efx(bund)); nfull += 1
        elif tag.startswith("lemma-"):
            e = int(tag[6:])
            assert got == [x for x in range(M) if x != e], line
            assert pins is not None and any(pins[typ[i]] == e and len(bund[i]) <= 1 for i in range(N)), line
            if use_lemma:
                F.append(not_efx(bund)); nlem += 1
        elif tag.startswith("lemma2-"):
            # several insertions at once (H11): the removed chores E are pairwise different, and for each of them
            # some agent whose type is pinned to it holds at most one chore
            E = [int(x) for x in tag[7:].split(".")]
            assert len(set(E)) == len(E) >= 2 and got == [x for x in range(M) if x not in E], line
            assert pins is not None and all(any(pins[typ[i]] == e and len(bund[i]) <= 1 for i in range(N)) for e in E), line
            if use_lemma:
                F.append(not_efx(bund)); nlem += 1
        else:
            raise SystemExit("bad line: " + line)
    ncut = 0
    if use_import:
        def known(t, r):
            return t <= 2 or r <= 2 * t or (t == 3 and r <= 8)
        for g in range(1, N):
            t = N - g
            for B in itertools.combinations(range(N), t):
                A = [a for a in range(N) if a not in B]
                for i in [None] + (A if pins is not None else []):
                    e = None if i is None else pins[typ[i]]
                    pool = [x for x in range(M) if x != e]
                    if not known(t, len(pool) - g):
                        continue
                    for S in itertools.combinations(pool, g):
                        lits = []
                        for q in B:
                            tot = cost(typ[q], list(S)) + (c[typ[q]][e] if e is not None else 0)
                            lits += [t * c[typ[q]][x] + tot < 1 for x in S]
                        F.append(z3.Or(lits)); ncut += 1
    s = z3.Solver()
    s.set("arith.solver", 2)
    s.add(F)
    if out:
        open(out, "w").write("(set-logic QF_LRA)\n" + s.to_smt2())
    if os.environ.get("VERIFY_DUMP_ONLY"):
        print("DUMPED %s full=%d lemma=%d cuts=%d" % (out, nfull, nlem, ncut), flush=True)
        return
    t0 = time.time()
    r = s.check()
    print("VERIFY N=%d M=%d types=%s pins=%s mode=%s full=%d lemma=%d cuts=%d result=%s seconds=%.0f%s" % (
        N, M, sys.argv[3], sys.argv[4], mode, nfull, nlem, ncut, r, time.time() - t0,
        " cube=" + cube if cube else ""), flush=True)


main()
```
