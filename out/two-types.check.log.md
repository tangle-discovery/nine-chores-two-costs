# two-types.check.log

Checks 2 and 3 of proof.md Section 4: the formula written by check_cert.py, decided by the z3 binary and by cvc5.

```text
== python3 check_cert.py 2,2 0,1 two-types.clauses two-types.smt2 ==
CHECK_CERT wrote two-types.smt2: types=2,2 pins=0,1 full=2976 lemma=509 distinct_lines=3485

== z3 smt.arith.solver=2 two-types.smt2 (z3 5.5.0 binary; empty = not finished when the run ended) ==
Z3BIN smt.arith.solver=2 two-types.smt2 result=unsat seconds=2387

== python3 cvc5run.py two-types.smt2 (cvc5 1.5.0; empty = not finished when the run ended) ==
CVC5 two-types.smt2 result=unsat seconds=7427
```
