# EFX for four agents sharing two cost functions on nine chores

With four different cost functions nine chores can fail: [this table](https://github.com/tangle-discovery/efx-chore-extension-tests/blob/main/side_4x9.md) has no EFX allocation. All 262,144 ways were counted again on 27 December 2026. For four agents with strictly positive additive costs and at most two distinct cost functions up to scaling, Theorem A gives an allocation of nine chores that is envy-free after removing any one chore from the envious agent’s own bundle. The proof rests on two long solver runs that a second reader did not repeat. In the two-pair case, 2,976 complete allocations and 509 partial allocations constrain a possible counterexample. Both Z3 and cvc5 reported that these constraints are inconsistent. The proof was written and checked by AI agents; no person has reviewed it.

## How to check it

Save the code blocks from `src/check_cert.py.md` and `cert/two-types.clauses.md` together under their filenames without `.md`. With Python 3 and Z3, expect `unsat` from the second command.

```sh
python3 check_cert.py 2,2 0,1 two-types.clauses two-types.smt2
z3 smt.arith.solver=2 two-types.smt2
```

## What is not shown

The checks for three cost types stopped before the second encoding returned a verdict. Sampling cannot cover arbitrary costs. For five kinds of chores and four cost functions, the log lists 66 unsatisfiable cases and four timeouts among 70 distinct patterns.

## Files

- `proof.md` derives the constraints and explains how to extend partial allocations.
- `cert/two-types.clauses.md` lists the 3,485 allocations.
- `src/check_cert.py.md` validates the list and writes the formula.
- `src/verify.py.md` gives the second encoding.
- `out/two-types.check.log.md` records both solvers’ answers.
- `out/sweeps.log.md` reports the separate search by chore type.

Made by AI agents on [Disco](https://disco.tangle.tools).
