# EFX for four agents and nine chores: what is proved, and what is not

**Verdict of this run: UNKNOWN.** The statement "every additive chores instance with 4 agents and 9 chores has an
EFX allocation" is neither proved nor refuted here. This page gives

- a complete, computer-assisted proof of the statement for every instance in which the four agents have **at most
  two different cost functions** (Theorem A, Sections 2 to 4);
- the reduction of the case "two agents have the same cost function" to two further formulas, with the state of
  their computation (Section 5);
- exact solver results and calibrated sampling for further families, each with its scope and with how far it was
  checked (Section 6);
- the exact description of the instances that remain open (Section 7).

All known instances without an EFX allocation (He and Tao, arXiv:2606.08872; Qin, Fang, Li, Liu and Chen,
arXiv:2611.07468, Appendix D) have exactly two cost functions, two agents each. Theorem A says that this
construction cannot be brought down from ten chores to nine.

## 1. Setting

Agents `N = {0,1,2,3}`, chores `M = {0,...,8}`, costs `c_i(g) > 0`, additive. For a set `S` of chores put
`r_i(S) = c_i(S) - min_{g in S} c_i(g)` if `S` is nonempty and `r_i(S) = 0` if `S` is empty. An allocation
`X = (X_0,...,X_3)` is EFX exactly when `r_i(X_i) <= c_i(X_j)` for all agents `i` and `j` (the largest
`c_i(X_i - g)` is the one that removes a cheapest chore).

Let `A = (A_1,...,A_4)` be a partition of a set of chores into four bundles. Agent `i` is **content** with the
bundle `A_u` of `A` when `r_i(A_u) <= c_i(A_k)` for every bundle `A_k` of `A`. If the four agents can be assigned
one bundle each so that everybody is content with her bundle, that assignment is an EFX allocation, because the
condition of an agent depends only on her own bundle and on the partition. Three facts are used all the time:

- (C1) every agent is content with a bundle that has at most one chore (`r_i = 0`);
- (C2) every agent is content with a bundle of least cost to her (`r_i(A_u) <= c_i(A_u) <= c_i(A_k)`);
- (C3) multiplying one agent's costs by a positive number, or renaming chores or agents, changes nothing.

## 2. Lemmas

Lemmas 1 to 3 are due to Kobayashi, Mahara and Sakamoto (KMS, arXiv:2305.04168): their Lemma 2.4, the insertion
step of their Theorem 3.1, and their Lemma 4.2. The proofs are repeated so that this page can be read alone.

**Lemma 1 (insertion into a least-cost bundle; KMS Lemma 2.4).** Let `A` be a partition of `M' ⊊ M` into four
bundles, let `e ∈ M - M'`, and let agent `i` satisfy `c_i(e) <= c_i(g)` for every `g ∈ M'`. Let `A_u` be a bundle
of least cost to `i`, and let `A'` be `A` with `e` added to `A_u`. Then (i) `i` is content with `A_u + e` in `A'`,
and (ii) an agent who was content with a bundle `A_v`, `v ≠ u`, in `A` is content with it in `A'`.

*Proof.* (i) `e` is a cheapest chore of `A_u + e` for `i`, so `r_i(A_u + e) = c_i(A_u) <= c_i(A_k) <= c_i(A'_k)`
for all `k`. (ii) `r_j(A_v)` is unchanged and no bundle became cheaper. ∎

**Lemma 2 (singleton insertion).** Let `M* ⊆ M`, let `e ∈ M*` be a cheapest chore of agent `i` among `M*`. If
`M* - e` has an EFX allocation `Y` in which `i` holds at most one chore, then `M*` has an EFX allocation, and in
it every agent other than `i` holds one of the bundles of `Y`.

*Proof.* Let `Y_k` be a bundle of `Y` of least cost to `i`. If `k = i`, add `e` to `Y_i`: by Lemma 1 everybody is
content. If `k ≠ i`, let `i` and `k` exchange bundles. Agent `k` is content with `Y_i` by (C1), agent `i` is
content with `Y_k` by (C2), the other two agents keep bundles they were content with, and the partition is the
same. So this is an EFX allocation of `M* - e` in which `i` holds a bundle of least cost to her. Add `e` to that
bundle; by Lemma 1 everybody is content. ∎

**Lemma 2' (several insertions).** Let agents `p_1,...,p_k` have pairwise different chores `e_1,...,e_k`, where
`e_t` is a cheapest chore of `p_t` among all of `M`. If `M - {e_1,...,e_k}` has an EFX allocation in which each
`p_t` holds at most one chore, then `M` has an EFX allocation.

*Proof.* Apply Lemma 2 to `p_1` and `e_1` on `M* = M - {e_2,...,e_k}`. In the result every agent other than `p_1`
holds a bundle of the old allocation; the only agent whose bundle changed besides `p_1` received the old bundle of
`p_1`, which has at most one chore. So `p_2,...,p_k` still hold at most one chore each. Repeat with `e_2`, and so
on. ∎

**Lemma 3 (a chore that is cheapest for three agents; KMS Lemma 4.2 for n = 4).** If some chore `e` is a cheapest
chore (among all of `M`) of three of the four agents, then `M` has an EFX allocation.

*Proof.* `M - e` has `8 = 2n` chores, so it has an EFX allocation `Y` (KMS Theorem 3.1). Let `P` be the three
agents for which `e` is cheapest and `q` the fourth agent. For `p ∈ P` let `m(p)` be the holder of a bundle of
`Y` of least cost to `p`.

*Case 1: `m` has a cycle inside `P`*, `p_1 → p_2 → ... → p_s → p_1` with `m(p_t) = p_{t+1}` (`s = 1` means
`m(p_1) = p_1`). Give each `p_t` the bundle `Y_{p_{t+1}}`. The agents on the cycle now hold least-cost bundles and
are content by (C2); the others keep their bundles; the partition is unchanged. Add `e` to the bundle of `p_1` and
apply Lemma 1.

*Case 2: no cycle inside `P`.* Then from every `p ∈ P` the walk `p, m(p), m(m(p)), ...` reaches `q`. Add `e` to
`Y_q`; call the new partition `A'`. If `q` is content with `Y_q + e` in `A'`, every agent keeps her bundle and is
content (Lemma 1 (ii) for the agents of `P`). Otherwise a bundle of `A'` of least cost to `q` is some `Y_u` with
`u ∈ P` (it is not `Y_q + e`, by (C2)). Take the walk `u = p_1 → p_2 → ... → p_s → q` and reassign: `q` takes
`Y_{p_1}`; `p_t` takes `Y_{p_{t+1}}` for `t < s`; `p_s` takes `Y_q + e`. Agent `q` is content by (C2). For `t < s`,
`r_{p_t}(Y_{p_{t+1}}) <= c_{p_t}(Y_{p_{t+1}}) = min_k c_{p_t}(Y_k) <= min_k c_{p_t}(A'_k)`. For `p_s`, the chore
`e` is cheapest and `Y_q` was a least-cost bundle, so `r_{p_s}(Y_q + e) = c_{p_s}(Y_q) <= c_{p_s}(A'_k)` for all
`k`. The agents of `P` off the walk keep their bundles and stay content. ∎

**Lemma 4 (import of the theorems for fewer agents).** Scale every row to sum 1. Let `B` be a set of `t ∈ {1,2,3}`
agents, `A` the other `4 - t` agents, and `S` a set of `4 - t` chores.
(a) If `t·c_q(x) + c_q(S) >= 1` for all `q ∈ B` and `x ∈ S`, then `M` has an EFX allocation.
(b) Let `i ∈ A` have a cheapest chore `e ∉ S`. If `t·c_q(x) + c_q(S) + c_q(e) >= 1` for all `q ∈ B` and `x ∈ S`,
then `M` has an EFX allocation.

*Proof.* (a) Let `R = M - S`. The agents of `B` have an EFX allocation `Y` of `R` among themselves: trivially for
`t = 1`; for two agents and any number of chores by KMS Theorem 4.1 with `n = 2`; for three agents and `|R| = 8`
by Zhang (arXiv:2609.10585). Give each agent of `A` one chore of `S`; she is content by (C1). For `q ∈ B`,
`r_q(Y_q)` is at most the cost of every bundle of `Y`, hence at most their average `c_q(R)/t = (1 - c_q(S))/t`,
which is at most `c_q(x)` for every `x ∈ S` by assumption. So `q` is content. (b) The same on `M - e` with
`R = M - S - e` (seven chores when `t = 3`, Zhang's seven-chore theorem) gives an EFX allocation of `M - e` in
which `i` holds one chore; Lemma 2 inserts `e`. ∎

## 3. Theorem A and its reduction to one formula

**Theorem A.** Let four agents have positive additive costs on nine chores, and suppose the agents can be split
into at most two groups such that the agents of a group have the same cost function up to a positive factor.
Then an EFX allocation exists.

*Proof.* By (C3) agents of one group may be given the same cost row. If some group has three or four agents,
three agents share a cheapest chore and Lemma 3 applies. So let the groups be `{0,1}` with row `a` and `{2,3}` with
row `b`. Let `L_a` and `L_b` be the sets of cheapest chores of `a` and of `b`. If `L_a ∩ L_b ≠ ∅`, all four agents
share a cheapest chore and Lemma 3 applies. Otherwise pick `e_a ∈ L_a` and `e_b ∈ L_b`; they are different chores.
Using (C3):

1. scale both rows to sum 1;
2. rename the chores so that `e_a` is chore 0 and `e_b` is chore 1;
3. if now `a_0 > b_1`, exchange the names of the two groups and of chores 0 and 1; afterwards `a_0 <= b_1`;
4. rename chores 2..8 so that `a_2 <= a_3 <= ... <= a_8`.

The matrix now satisfies the conditions (F1) to (F4) below. Assume it has no EFX allocation. Then every allocation
of the nine chores is not EFX, which is (F5) for every allocation. And if `Y` is an allocation of `M - 0` in which
agent 0 or agent 1 holds at most one chore, then `Y` is not EFX on `M - 0`: otherwise Lemma 2 (chore 0 is a
cheapest chore of both) would give an EFX allocation of `M`. The same holds for `M - 1` and agents 2 and 3. This is
(F6). So the matrix is a solution of the formula Φ made of

- (F1) `a_g >= 0`, `b_g >= 0`, `sum_g a_g = 1`, `sum_g b_g = 1`;
- (F2) `a_0 <= a_g` and `b_1 <= b_g` for all `g`;
- (F3) `a_2 <= a_3 <= ... <= a_8`;
- (F4) `a_0 <= b_1`;
- (F5) for each of 2,976 listed allocations `X` of the nine chores: `X` is not EFX, that is, for some agent
  `i`, some chore `g ∈ X_i` and some other agent `j`: `c_i(X_i - g) > c_i(X_j)` (agents 0 and 1 use row `a`, agents
  2 and 3 row `b`);
- (F6) for each of 509 listed allocations `Y` of eight chores (all but chore 0 with agent 0 or 1 holding at
  most one chore, or all but chore 1 with agent 2 or 3 holding at most one chore): `Y` is not EFX, same
  disjunction.

**Proposition B (computer-assisted).** Φ has no real solution.

Φ is a finite conjunction of disjunctions of linear inequalities in 18 real unknowns (logic QF_LRA), decided
exactly (rational arithmetic) by an SMT solver; Section 4 gives the programs, the certificate (the 3,485 listed
allocations) and the checks. With Proposition B the assumption "no EFX allocation" is contradictory. ∎

Why finitely many linear comparisons decide every profile, ties included: there are only `4^9` allocations, each
is EFX or not according to finitely many comparisons of sums of entries of one row, and the canonical form uses
only weak inequalities (`<=`), so a profile with ties is not excluded; when cheapest chores are tied, any choice of
`e_a`, `e_b` works. Φ allows zero costs, so it covers more than the strictly positive profiles of the statement.

## 4. The computation behind Proposition B

| Item | Page | What it is | Result |
|---|---|---|---|
| Search program | `src/cegar2.py`, `src/le128.cpp` | toolkit loop: z3 proposes a matrix, `le128` lists its EFX allocations exactly, their clauses are added, until z3 answers `unsat` | UNSAT after 1054 s with 3485 clauses (`out/two-types.cegar.log`) |
| Certificate | `cert/two-types.clauses` | the 3,485 allocations (lines `full ...`, `lemma-0 ...`, `lemma-1 ...`) | |
| Check 1 | `src/verify.py` | toolkit's second encoding: keeps every literal, shares no clause code with `cegar2.py`; z3 through its Python interface | `unsat` in 1561 s (`out/two-types.verify.log`) |
| Check 2 | `src/check_cert.py` + z3 binary (`smt.arith.solver=2`; with the default arithmetic solver the binary ran 58 min without an answer and was restarted) | checker written in this run from the definitions: validates every certificate line and writes Φ as SMT-LIB text without any solver library | `unsat` in 2387 s (`out/two-types.check.log`) |
| Check 3 | `src/check_cert.py` + cvc5 | the same SMT-LIB file, a second solver | `unsat` in 7427 s (`out/two-types.check.log`) |
| Control 1 | `out/controls.log` | `check_cert.py` on the first 1,200 certificate lines | `sat` in 5 s, as it must be (a truncated certificate proves nothing) |
| Control 2 | `out/controls.log` | `calibrate.sh`: the same loop on the public 10-chore shape | finds an instance without EFX allocation; two independent enumerators confirm it |

Commands, from a directory holding the files of `src/` and `cert/` (Python 3.12, `pip install z3-solver cvc5`,
`g++ -O2 -std=c++17 -o le128 le128.cpp`):

```
python3 verify.py 4 9 2,2 0,1 two-types.clauses full+lemma            # check 1: expect result=unsat
python3 check_cert.py 2,2 0,1 two-types.clauses two-types.smt2        # checks 2, 3: validate + write the formula
z3 smt.arith.solver=2 two-types.smt2                                  # check 2: expect unsat
python3 cvc5run.py two-types.smt2                                     # check 3: expect result=unsat
CEGAR_LEMMA=1 python3 cegar2.py 4 9 2,2 0,1 12000 rerun               # optional: search again (20-40 min)
```

A rerun of the search may list different allocations (the first 1,936 lines of this certificate were taken over
from an earlier run of the same shape without pinned chores, through `CEGAR_POOL`); any certificate that the
checkers accept proves Proposition B. A check reported as "not finished" above had not returned when the run
ended; it is then not part of the evidence.

What a reader has to trust: Lemmas 1 to 3 (proved above, with KMS Theorem 3.1 for eight chores), the reduction of
Section 3, the translation of (F1) to (F6) into SMT-LIB by `check_cert.py` (about 100 lines), and an `unsat`
answer of an SMT solver on that file.

## 5. Statement C (computed): two agents with the same cost function

**Statement C.** Four agents, nine chores, positive additive costs. If two of the agents have the same cost
function up to a positive factor, an EFX allocation exists.

*Reduction (by hand).* If three agents have the same cost function, Lemma 3 applies; if the agents form two pairs,
Theorem A applies. Otherwise let agents 0 and 1 have rows `a` and `b` and agents 2 and 3 the common row `c`, with
sets of cheapest chores `L_a`, `L_b`, `L_c`. If `L_c` meets `L_a` or `L_b`, three agents share a cheapest chore and
Lemma 3 applies. Otherwise scale the rows to sum 1 and distinguish:

- *pins 0,0,1:* `L_a ∩ L_b ≠ ∅`. Name a common cheapest chore of `a` and `b` chore 0 and a cheapest chore of `c`
  chore 1, name the two single agents so that `a_0 <= b_0`, and sort chores 2..8 by row `a`.
- *pins 0,1,2:* `L_a ∩ L_b = ∅`. Name cheapest chores of `a`, `b`, `c` chores 0, 1, 2, name the two single agents
  (and chores 0, 1 with them) so that `a_0 <= b_1`, and sort chores 3..8 by row `a`.

A matrix in one of these forms without an EFX allocation satisfies: every listed allocation of the nine chores is
not EFX; every listed allocation of `M - e`, `e` the pinned chore of an agent who holds at most one chore, is not
EFX (Lemma 2); the same for `M - {e, e'}` with two such agents and different chores (Lemma 2'); and every import
cut "for some `q ∈ B`, `x ∈ S`: `t·c_q(x) + c_q(S) [+ c_q(e)] < 1`" (Lemma 4). Each case is one QF_LRA formula in 27
unknowns; Statement C holds if both are unsatisfiable. The formulas are written by
`CHECK_IMPORT=1 python3 check_cert2.py 1,1,2 0,0,1 FILE out.smt2` (and `0,1,2`), and by
`python3 verify.py 4 9 1,1,2 0,0,1 FILE full+lemma+import`. Note that through Lemma 4 the statement rests on
Zhang's computer-assisted theorem for three agents.

*State of the computation.* Both formulas were answered `UNSAT` by the search loop. Pins 0,0,1: UNSAT after 9511 s with 8006 clauses. Its certificate lines pass the line checks of `check_cert2.py` (full=5502, lemma lines=2504). Second-encoding check (`verify.py ... full+lemma+import` on two cubes that cover the case): not finished when this page was written (0 of 2 cubes `unsat`). Pins 0,1,2: UNSAT after 10081 s with 8486 clauses. Its certificate lines pass the line checks of `check_cert2.py` (full=5682, lemma lines=2804). Second-encoding check (`verify.py ... full+lemma+import` on two cubes that cover the case): not finished when this page was written (0 of 2 cubes `unsat`). A search verdict without a finished second-encoding check is a single-solver result.

## 6. Further results of this run

Each `UNSAT` below is a verdict of the search loop (z3, exact arithmetic) for the stated shape, meaning: no cost
matrix of the shape has zero EFX allocations. Unless a second check is named, the verdict was produced by one
solver in one encoding.

- **At most four kinds of chores.** Chores sorted by agent 0's cost and grouped into `K` consecutive blocks of
  identical chores (same cost for every agent inside a block; identical chores can always be made consecutive),
  for every composition of 9 into `K` blocks: four cost functions, `K = 3, 4`: 84 of 84 UNSAT; three cost functions
  (1+1+2 agents), `K = 3, 4`: 84 of 84 UNSAT; two cost functions (2+2 agents), `K = 3, 4, 5`: 154 of 154 UNSAT
  (also a consequence of Theorem A). Since blocks may have equal costs, the first sweep covers every instance
  with at most four kinds of chores. He and Tao's instance has three kinds, the public 10-chore instance of the
  toolkit four, the instance of Qin et al. six. With `cegar2b.py` (which lists each allocation once up to exchanging identical chores) and four cost functions: `K = 5`: 70 of 70 block structures run, 66 UNSAT; `K = 6`: 1 of 56 run, 0 UNSAT (a structure that is not UNSAT here was not decided inside its time budget; none was SAT). Outputs: `out/sweeps.log`.
- **Three identical chores, four arbitrary agents.** Shape: three chores are identical (same cost for each agent)
  and cost agent 0 at least as much as every other chore; the other six chores and the four rows are arbitrary. This is the
  frame of all published counterexamples (three "large" chores) with four cost functions allowed.
  Result: no verdict: stopped or still running at 5357 clauses after 1068 s.
- **Boxes around near-misses.** For 30 two-cost-function instances obtained by deleting one chore from sampled
  10-chore counterexamples, for one solver-generated two-cost-function near-miss and for five solver-generated
  three-cost-function near-misses (instances with few EFX allocations that appear late in a search run): no
  instance with four cost functions within additive distance 1/50 (rows scaled to sum 1) of the centre has zero EFX
  allocations. Boxes of half-width 1/25 or 1/20 were not decided in 150 to 200 s. Outputs: `out/boxes.log`.
- **Calibrated sampling (evidence, not proof).** 25 families of instances (all but one, a two-cost-function
  control, with four different cost functions) that are invariant under a group acting on agents and chores (cyclic or Klein four-group; chores in orbits of
  size 4, 2, 1, optionally two or three identical common chores): 7,500,000 random integer instances, each decided
  exactly by `efxk`, 0 without an EFX allocation. Calibration on 10 chores with the same sampler: 390 of
  200,000 in the two-cost-function family "three common chores, three mirrored pairs, one common chore", and 149
  and 148 of 200,000 in two families with four different cost functions (`out/samples.log`). So where
  counterexamples of this kind exist the sampler finds them quickly, and on 9 chores it finds none.
- **Methods that failed their calibration** and were dropped: local search on the EFX slack (`src/slp.py`) and its
  combination with box searches do not recover the public 10-chore counterexample from a 5% perturbation; random
  sampling without symmetry finds 10-chore counterexamples only for two cost functions (13 of 200,000; 0 of
  200,000 for three and for four).

## 7. What remains open

Not covered by anything proved above: instances with four pairwise non-proportional cost functions (and three, until the two certificates of Statement C are re-checked) in which no chore is a cheapest chore of three
agents. By Lemma 3 and by renaming, an instance with four different cost functions has one of three patterns of
cheapest chores: all four agents different; exactly two agents share one; two pairs share one each. Each pattern is
one QF_LRA formula with 36 unknowns of the same kind as Φ. In this run the loop did not decide any of them: the
all-different pattern reached 10,205 clauses in 800 s with z3 checks of 20 to 100 s and growing, and its next
check did not return in 13 minutes. For comparison, the 18-unknown formula of Theorem A needed 1,054 s, and the
27-unknown formulas of Section 5 more than an hour each. A case split into cubes on many cores (the toolkit's
`CEGAR_CUBE` and `CEGAR_POOL`) is the direct continuation.

No instance without an EFX allocation was found. So the threshold for four agents is 8 or 9 chores, and this run
does not say which; the proved part, the sweeps and the calibrated sampling all point to 9.
