VERDICT: UNKNOWN

Statement under study: every additive chores instance with 4 agents and 9 chores (strictly positive costs) has an EFX allocation. This run neither proves nor refutes it. No instance without an EFX allocation was found; no proof covering all cost profiles was completed.

## What is proved (see `proof.md`)

- **Theorem A.** If the four agents have at most two different cost functions (up to scaling), an EFX allocation
  exists. Agent groups of sizes 4 and 3+1 follow from a lemma of Kobayashi, Mahara and Sakamoto; groups of sizes
  2+2 are reduced by hand to one linear-arithmetic formula in 18 unknowns, which is unsatisfiable. The certificate
  is a list of 3,485 allocations (`cert/two-types.clauses`). The search run answered UNSAT after 1054 s with 3485 clauses.
  Independent checks of the certificate: `verify.py` (toolkit's second encoding, z3): `unsat` in 1561 s; `check_cert.py` formula, z3 binary: `unsat` in 2387 s; `check_cert.py` formula, cvc5: `unsat` in 7427 s.
- **Lemma 3 of `proof.md`** (Kobayashi, Mahara and Sakamoto): if one chore is a cheapest chore of three agents, an
  EFX allocation exists.

Consequence of Theorem A: the two-cost-function construction behind every published counterexample (13 chores, He
and Tao; 10 chores, Qin et al.) cannot be brought down to 9 chores.

## What is computed with one solver only (search results, not re-checked)

- **Statement C (computed, NOT fully re-checked by a second encoding).** If two of the four agents have the same cost function (up to scaling), an EFX
  allocation exists. Two more formulas of the same kind (27 unknowns each) were answered `UNSAT`. Both formulas were answered `UNSAT` by the search loop. Pins 0,0,1: UNSAT after 9511 s with 8006 clauses. Its certificate lines pass the line checks of `check_cert2.py` (full=5502, lemma lines=2504). Second-encoding check (`verify.py ... full+lemma+import` on two cubes that cover the case): not finished when this page was written (0 of 2 cubes `unsat`). Pins 0,1,2: UNSAT after 10081 s with 8486 clauses. Its certificate lines pass the line checks of `check_cert2.py` (full=5682, lemma lines=2804). Second-encoding check (`verify.py ... full+lemma+import` on two cubes that cover the case): not finished when this page was written (0 of 2 cubes `unsat`). A search verdict without a finished second-encoding check is a single-solver result.
  The formulas use, besides the lemmas, "import cuts" that rest on the published theorems for two and three agents
  (Zhang's is itself computer-assisted). See `proof.md`, Section 5.
- At most four kinds of chores (chores of one kind are identical for every agent), any four cost functions: no
  instance without an EFX allocation (84 of 84 block structures with 3 or 4 blocks `UNSAT`; with 5 blocks 70 of 70 run, 66 `UNSAT`, four not decided in 200 s; `out/sweeps.log`).
- No instance without an EFX allocation within distance 1/50 of 36 near-misses with two or three cost functions
  (`out/boxes.log`).
- Random sampling of 25 symmetric families, all but one with four different cost functions (7,500,000 instances in all, each decided
  exactly): 0 instances without an EFX allocation. On 10 chores the same sampler finds such instances at a rate
  near 1 in 1,300 in two analogous families with four different cost functions (`out/samples.log`). This is
  evidence, not proof.
- Three identical chores that are the most expensive ones for some agent, four arbitrary cost functions: no verdict: stopped or still running at 5357 clauses after 1068 s.

## What is not proved

Instances with four pairwise non-proportional cost functions (and three, until the two certificates of Statement C are re-checked) in which no chore is a cheapest chore of three agents. The exact solver loop did not decide
these shapes inside this run (4 hours, 4 cores). Whether the threshold for four agents is 8 or 9 chores is
therefore still unknown; everything found here points to 9, but pointing is not a proof.

ANSWER: UNKNOWN
