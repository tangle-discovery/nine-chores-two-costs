# controls.log

Controls: the checker rejects a degraded certificate, and the search loop finds the public 10-chore counterexample.

```text
== control 1: check_cert.py on a truncated certificate (first 1200 lines) must be satisfiable ==
CHECK_CERT wrote truncated.smt2: types=2,2 pins=0,1 full=1200 lemma=0 distinct_lines=1200
CHECK_CERT solver=timeout 300 z3 answer=sat seconds=5

== control 2: calibrate.sh (public 10-chore answer: an instance without EFX allocation exists) ==
c1.json: agents=4 chores=10 efx_allocations=0
NONE nodes=101342
C1 PASS: SAT, both deciders find no EFX allocation, all 10 one-chore-removed controls have one
INSTANCE types=2,2 | 6 6 6 78 223 223 223 247 247 247 ; 32 32 32 17 2 2 2 44 44 44
VERDICT N=4 M=10 types=2,2 pins=none lemma=0 import_cuts=0 SAT iterations=20 clauses=3132 lemma_clauses=0 atoms=12032 seconds=3
```
