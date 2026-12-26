# cegar2b.py

```python
#!/usr/bin/env python3
"""cegar2.py: decide whether some additive chores instance of a given shape has no EFX allocation.
The method (one clause of strict linear
inequalities per allocation, decided by an SMT solver over the reals) is that of Zhang, arXiv 2609.10585, with the
clauses added lazily.

usage: cegar2.py N M TYPES PINS BUDGET_SECONDS LOG
  TYPES  sizes of the agent types, e.g. 1,1,1,1 or 2,2 (agents of one type share a cost row)
  PINS   "none", or for each type the chore that is a cheapest chore of that type, e.g. 0,1,2,3 or 0,0,1,2.
         The pinned chores must be 0..p-1.
  env    CEGAR_K (clauses added per round, default 400), CEGAR_LEMMA=1 (singleton-insertion clauses, needs PINS),
         CEGAR_ARITH (z3 arith.solver, default 2), CEGAR_SEED, CEGAR_CUBE (case split, e.g. "1:4<=8,2:4>8")

Unknowns: costs c[t][e] >= 0 with sum 1 per type (a type with all costs zero has an EFX allocation: one of its
agents takes everything; scaling a row changes nothing).
An allocation X is not EFX exactly when some agent i with |X_i| >= 2, some chore e of X_i and some other bundle j
have c_i(X_i - e) > c_i(X_j). "No allocation is EFX" is the conjunction of these disjunctions.

Loop: ask z3 for costs satisfying the clauses so far; list EFX allocations of those costs exactly (./le128 on an
integer scaling of the rational model); none => the model is an instance with no EFX allocation (SAT); otherwise
add their clauses and repeat. UNSAT => the listed allocations (file LOG.clauses) are a finite set that no cost
matrix of this shape kills simultaneously: every instance of the shape has an EFX allocation.

Canonical form (without loss of generality inside the stated shape):
  PINS none: chores sorted so that type 0's costs are nondecreasing.
  PINS given: chore PINS[t] is a cheapest chore of type t; the unpinned chores are sorted by type 0's cost;
  two consecutive types of equal size whose pins play the same role (same chore, or each used by that type only)
  are ordered by the cost of their pinned chore.
Lemma clauses (CEGAR_LEMMA=1), sound by the insertion argument of Kobayashi-Mahara-Sakamoto (arXiv 2305.04168,
Lemma 2.4 and Observation 2.2(i)): if e is a cheapest chore of agent i and M - e has an EFX allocation in which
i holds at most one chore, then M has an EFX allocation. So in an instance with no EFX allocation, every
allocation Y of M - PINS[t] in which an agent of type t holds at most one chore is not EFX on M - PINS[t].
"""
import os
import subprocess
import sys
import time
from fractions import Fraction
from math import lcm

import z3


class YicesSolver:
    """CEGAR_SOLVER=yices: Yices 2 (yices-smt2 --incremental) behind the calls the loop makes. z3 is then used only
    to build the terms; each asserted term is sent as its SMT-LIB text (term.sexpr())."""

    def __init__(self, names):
        import shutil
        exe = os.environ.get("YICES_BIN") or shutil.which("yices-smt2") or "yices-smt2"
        self.p = subprocess.Popen([exe, "--incremental"], stdin=subprocess.PIPE, stdout=subprocess.PIPE,
                                  stderr=subprocess.STDOUT)
        self.names = names
        self.timeout = None
        self.why = ""
        self._send("(set-logic QF_LRA)")
        for row in names:
            for v in row:
                self._send("(declare-fun %s () Real)" % v)

    def _send(self, line):
        self.p.stdin.write((line + "\n").encode())

    def set(self, key, value):
        if key == "timeout":
            self.timeout = value / 1000.0

    def add(self, term):
        self._send("(assert %s)" % term.sexpr().replace("\n", " "))

    def _read(self, deadline):
        # one answer = complete lines with balanced parentheses, read from the raw descriptor (a buffered
        # readline after select would hide lines that are already in Python's buffer)
        import select
        fd = self.p.stdout.fileno()
        buf = b""
        while True:
            left = None if deadline is None else deadline - time.time()
            if left is not None and left <= 0:
                return None
            r, _, _ = select.select([fd], [], [], left)
            if not r:
                return None
            chunk = os.read(fd, 1 << 16)
            if not chunk:
                return buf.decode().strip() or None
            buf += chunk
            if buf.endswith(b"\n") and buf.strip() and buf.count(b"(") == buf.count(b")"):
                return buf.decode().strip()

    def check(self):
        self._send("(check-sat)")
        self.p.stdin.flush()
        ans = self._read(None if self.timeout is None else time.time() + self.timeout)
        if ans == "sat":
            return z3.sat
        if ans == "unsat":
            return z3.unsat
        self.why = "timeout" if ans is None else ans[:200]
        if ans is None:
            self.p.kill()
        return z3.unknown

    def reason_unknown(self):
        return self.why

    def rows(self):
        import re
        flat = [v for row in self.names for v in row]
        self._send("(get-value (%s))" % " ".join(flat))
        self.p.stdin.flush()
        ans = self._read(time.time() + 600)
        vals = {}
        for mt in re.finditer(r"\((c_\d+_\d+)\s+(?:\(/\s*(\d+)\s+(\d+)\)|(\d+)/(\d+)|(\d+)(?:\.0)?)\s*\)", ans or ""):
            if mt.group(2):
                vals[mt.group(1)] = Fraction(int(mt.group(2)), int(mt.group(3)))
            elif mt.group(4):
                vals[mt.group(1)] = Fraction(int(mt.group(4)), int(mt.group(5)))
            else:
                vals[mt.group(1)] = Fraction(int(mt.group(6)))
        if len(vals) != len(flat):
            raise SystemExit("yices model not understood: %r" % (ans or "")[:400])
        return [[vals[v] for v in row] for row in self.names]


class Run:
    """One run of the loop: the shape, the solver with its constraints, the clauses used so far and the certificate.
    The steps of main() are its methods, in the order they add constraints (the order is part of the formula)."""

    def __init__(self, argv):
        self.N, self.M = int(argv[1]), int(argv[2])
        self.types_arg, self.pins_arg = argv[3], argv[4]
        self.sizes = [int(x) for x in argv[3].split(",")]
        self.pins = None if argv[4] == "none" else [int(x) for x in argv[4].split(",")]
        self.budget = float(argv[5])
        self.log = argv[6]
        self.K = int(os.environ.get("CEGAR_K", "400"))
        self.lemma = os.environ.get("CEGAR_LEMMA") == "1" and self.pins is not None
        self.lemma2 = os.environ.get("CEGAR_LEMMA2") == "1" and self.lemma
        self.T = len(self.sizes)
        assert sum(self.sizes) == self.N and (self.pins is None or len(self.pins) == self.T)
        self.typ = [t for t in range(self.T) for _ in range(self.sizes[t])]
        self.c = [[z3.Real("c_%d_%d" % (t, e)) for e in range(self.M)] for t in range(self.T)]
        self.use_yices = os.environ.get("CEGAR_SOLVER") == "yices"
        self.s = self.make_solver()
        self.sorted_from = 0
        self.cube = os.environ.get("CEGAR_CUBE", "")
        self.ncut = 0
        self.atoms = {}
        self.pick = os.environ.get("CEGAR_PICK") == "slack"
        self.LIST = int(os.environ.get("CEGAR_LIST", str(8 * self.K)))
        self.multi_sets = []
        self.used = set()
        self.f = None
        self.pool_glob = os.environ.get("CEGAR_POOL")
        self.pool_pos = {}

    def make_solver(self):
        if self.use_yices:
            return YicesSolver([["c_%d_%d" % (t, e) for e in range(self.M)] for t in range(self.T)])
        s = z3.Solver()
        s.set("arith.solver", int(os.environ.get("CEGAR_ARITH", "2")))
        if os.environ.get("CEGAR_SEED"):
            s.set("random_seed", int(os.environ["CEGAR_SEED"]))
        if os.environ.get("CEGAR_PHASE"):
            s.set("phase_selection", int(os.environ["CEGAR_PHASE"]))
        return s

    def add_rows_and_pins(self):
        s, c, T, M, pins, sizes = self.s, self.c, self.T, self.M, self.pins, self.sizes
        for t in range(T):
            for e in range(M):
                s.add(c[t][e] >= 0)
            s.add(z3.Sum(c[t]) == 1)
        if pins is None:
            self.sorted_from = 0
            return
        P = sorted(set(pins))
        assert P == list(range(len(P)))
        self.sorted_from = len(P)
        for t in range(T):
            for e in range(M):
                if e != pins[t]:
                    s.add(c[t][pins[t]] <= c[t][e])
        for t in range(T - 1):
            if os.environ.get("CEGAR_NOPINORDER") == "1":
                break                     # searches only: the agents keep the labels a shape gives them
            same = pins[t] == pins[t + 1]
            alone = pins.count(pins[t]) == 1 and pins.count(pins[t + 1]) == 1
            if sizes[t] == sizes[t + 1] and (same or alone):
                s.add(c[t][pins[t]] <= c[t + 1][pins[t + 1]])

    def add_search_restrictions(self):
        s, c, T, pins = self.s, self.c, self.T, self.pins
        if os.environ.get("CEGAR_PINMAX") and pins is not None:
            # searches only: every type's pinned (cheapest) chore costs it at most this share of its row
            for t in range(T):
                s.add(c[t][pins[t]] <= z3.RealVal(os.environ["CEGAR_PINMAX"]))
        if os.environ.get("CEGAR_BOUNDS"):
            # searches only: bounds on single costs, "t:e<=q" or "t:e>=q" (share q of row t), comma-separated
            import re as re_
            for lit in os.environ["CEGAR_BOUNDS"].split(","):
                mt = re_.fullmatch(r"(\d+):(\d+)(<=|>=)(\d+(?:/\d+)?)", lit)
                assert mt, lit
                v_ = c[int(mt.group(1))][int(mt.group(2))]
                q_ = z3.RealVal(mt.group(4))
                s.add(v_ <= q_ if mt.group(3) == "<=" else v_ >= q_)
        if os.environ.get("CEGAR_EQ"):
            # searches only: equal costs "t:e=u:f" (type t's cost of chore e equals type u's cost of chore f)
            for lit in os.environ["CEGAR_EQ"].split(","):
                l_, r_ = lit.split("=")
                t1_, e1_ = map(int, l_.split(":")); t2_, e2_ = map(int, r_.split(":"))
                s.add(c[t1_][e1_] == c[t2_][e2_])

    def add_sorting(self):
        if os.environ.get("CEGAR_NOSORT") == "1":
            # searches only: no sorting of the chores (the labeling is fixed by a box); clauses then keep every drop
            self.sorted_from = self.M
        for e in range(self.sorted_from, self.M - 1):
            self.s.add(self.c[0][e] <= self.c[0][e + 1])

    def add_cube(self):
        # case split: extra comparisons "t:e<=f" or "t:e>f" between two chores of one type. A set of runs whose
        # cubes take every sign pattern of the same comparisons covers the whole case; a clause found in one
        # cube ("this allocation is not EFX") holds in every instance without an EFX allocation, so clause files
        # may be shared between cubes.
        if not self.cube:
            return
        import re
        for lit in self.cube.split(","):
            mt = re.fullmatch(r"(\d+):(\d+)(<=|>)(\d+)", lit)
            assert mt, lit
            t_, e_, f_ = int(mt.group(1)), int(mt.group(2)), int(mt.group(4))
            assert t_ < self.T and e_ < self.M and f_ < self.M and e_ != f_
            self.s.add(self.c[t_][e_] <= self.c[t_][f_] if mt.group(3) == "<=" else self.c[t_][e_] > self.c[t_][f_])

    def add_box(self):
        # searches inside a box: "w|row of type 0|row of type 1|..." (integers or x = free, canonical labeling).
        # A row given in full: every cost within the factor 1 -+ w of the row scaled to sum 1. A row with free
        # entries: the given entries within the factor 1 -+ w of the row times a free positive scale.
        if not os.environ.get("CEGAR_BOX"):
            return
        s, c = self.s, self.c
        parts = os.environ["CEGAR_BOX"].split("|")
        wbox = Fraction(parts[0])
        assert len(parts) == self.T + 1
        for t in range(self.T):
            ent = parts[t + 1].split(",")
            assert len(ent) == self.M
            given = [(e, int(x)) for e, x in enumerate(ent) if x != "x"]
            if not given:
                continue
            if len(given) == self.M:
                tot = sum(v for _, v in given)
                for e, v in given:
                    r_ = Fraction(v, tot)
                    if os.environ.get("CEGAR_BOXADD") == "1":
                        # additive box: within wbox of the centre (and nonnegative)
                        s.add(c[t][e] >= z3.RealVal(str(max(Fraction(0), r_ - wbox))))
                        s.add(c[t][e] <= z3.RealVal(str(r_ + wbox)))
                        continue
                    s.add(c[t][e] >= z3.RealVal(str(r_ * (1 - wbox))))
                    s.add(c[t][e] <= z3.RealVal(str(r_ * (1 + wbox))))
            else:
                lam = z3.Real("lam_%d" % t)
                s.add(lam > 0)
                for e, v in given:
                    s.add(c[t][e] >= z3.RealVal(str(Fraction(v) * (1 - wbox))) * lam)
                    s.add(c[t][e] <= z3.RealVal(str(Fraction(v) * (1 + wbox))) * lam)

    def add_kinds(self):
        # control runs only: consecutive blocks of chores are identical copies (equal cost for every type)
        if not os.environ.get("CEGAR_KINDS"):
            return
        blocks = [int(x) for x in os.environ["CEGAR_KINDS"].split(",")]
        assert sum(blocks) == self.M
        e0 = 0
        for sz in blocks:
            for e in range(e0, e0 + sz - 1):
                for t in range(self.T):
                    self.s.add(self.c[t][e] == self.c[t][e + 1])
            e0 += sz

    def add_import_cuts(self):
        # Cuts that import existence theorems for fewer agents (rows sum to 1). Known cases used:
        #  one agent: any number of chores; two agents: any number (Kobayashi-Mahara-Sakamoto, Theorem 4.1, n = 2);
        #  three agents: at most 8 chores (KMS up to 6; Zhang, arXiv 2609.10585, for 7 and 8);
        #  n agents: at most 2n chores (KMS).
        # Construction: the agents of a set A take one chore each (the chores x of a set S); the other t agents
        # (set B) take an EFX allocation Y of the rest R, which exists when (t, |R|) is a known case. In Y,
        # r_q(Y_q) <= c_q(R) / t for q in B, so the whole allocation is EFX when t c_q(x) >= c_q(R) for all q in B,
        # x in S. With PINS, the same inside M - e for an agent i of A whose cheapest chore is e: the allocation
        # of M - e is EFX and i holds one chore, and e is inserted by the singleton-insertion lemma.
        # An instance with no EFX allocation violates each of these sufficient conditions:
        #   some q in B, x in S with  t c_q(x) + c_q(S) [+ c_q(e)] < 1.
        if os.environ.get("CEGAR_IMPORT") != "1":
            return
        import itertools
        N, M, pins, typ, c = self.N, self.M, self.pins, self.typ, self.c

        def known(t, r):
            return t <= 2 or r <= 2 * t or (t == 3 and r <= 8)
        seen_cut = set()
        for g in range(1, N):
            t = N - g
            for B in itertools.combinations(range(N), t):
                A = [a_ for a_ in range(N) if a_ not in B]
                variants = [None] + ([i for i in A] if pins is not None else [])
                for i in variants:
                    e = None if i is None else pins[typ[i]]
                    pool = [x for x in range(M) if x != e]
                    if not known(t, len(pool) - g):
                        continue
                    for S in itertools.combinations(pool, g):
                        key = (tuple(sorted(typ[q] for q in B)), S, e)
                        if key in seen_cut:
                            continue
                        seen_cut.add(key)
                        lits = []
                        for tq in sorted(set(typ[q] for q in B)):
                            base = z3.Sum([c[tq][x] for x in S]) + (c[tq][e] if e is not None else 0)
                            for x in S:
                                lits.append(t * c[tq][x] + base < 1)
                        self.s.add(z3.Or(lits)); self.ncut += 1

    def atom(self, t, plus, minus):
        key = (t, plus, minus)
        if key not in self.atoms:
            c = self.c
            lhs = z3.Sum([c[t][e] for e in plus]) if len(plus) > 1 else c[t][plus[0]]
            if minus:
                lhs = lhs - (z3.Sum([c[t][e] for e in minus]) if len(minus) > 1 else c[t][minus[0]])
            self.atoms[key] = lhs > 0
        return self.atoms[key]

    def clause(self, bund, removed=None):
        """bund[i] = tuple of chores of agent i; removed = a chore absent from this instance (lemma clauses)"""
        lits = []
        for i in range(self.N):
            t = self.typ[i]
            if len(bund[i]) < 2:
                continue
            if self.pins is not None and self.pins[t] in bund[i]:
                drops = (self.pins[t],)
            elif t == 0 and bund[i][0] >= self.sorted_from:
                # type 0's costs are nondecreasing over the sorted chores, so the lowest-numbered is a cheapest
                # (bundles are ascending tuples, so the first chore >= sorted_from means all are)
                drops = bund[i][:1]
            else:
                drops = bund[i]
            for e in drops:
                plus = tuple(x for x in bund[i] if x != e)
                for j in range(self.N):
                    if j != i:
                        lits.append(self.atom(t, plus, bund[j]))
        return z3.Or(lits) if lits else z3.BoolVal(False)

    def kcanon(self, bund):
        # identical chores (CEGAR_KINDS blocks) are interchangeable: hand the chores of each block out in
        # increasing order to the agents that hold them, agents in increasing order. Equivalent allocation.
        blocks = getattr(self, "_blocks", None)
        if blocks is None:
            blocks = []
            if os.environ.get("CEGAR_KINDS"):
                e0 = 0
                for sz in [int(x) for x in os.environ["CEGAR_KINDS"].split(",")]:
                    if sz > 1:
                        blocks.append(list(range(e0, e0 + sz)))
                    e0 += sz
            self._blocks = blocks
        if not blocks:
            return bund
        owner = {}
        for i in range(self.N):
            for e in bund[i]:
                owner[e] = i
        for blk in blocks:
            present = [e for e in blk if e in owner]
            holders = sorted(owner[e] for e in present)
            for e, h in zip(present, holders):
                owner[e] = h
        return tuple(tuple(sorted(e for e in owner if owner[e] == i)) for i in range(self.N))

    def canon(self, bund):
        return tuple(tuple(sorted(bund[i] for i in range(self.N) if self.typ[i] == t)) for t in range(self.T))

    def model_rows(self, m):
        rows = []
        yrows = self.s.rows() if self.use_yices else None
        for t in range(self.T):
            fr = []
            for e in range(self.M):
                if self.use_yices:
                    fr.append(yrows[t][e])
                    continue
                v = m.eval(self.c[t][e], model_completion=True)
                fr.append(Fraction(v.numerator_as_long(), v.denominator_as_long()))
            d = 1
            for f in fr:
                d = lcm(d, f.denominator)
            rows.append([int(f * d) for f in fr])
        return rows

    def run_le(self, rows, cols, single, k):
        big = max(max(r) for r in rows)
        rounded = big > 10**33
        if rounded:
            rows = [[round(v * 10**30 / max(r)) for v in r] for r in rows]
        inp = "%d %d %d %d\n" % (self.N, len(cols), k, single)
        inp += "\n".join(" ".join(str(rows[self.typ[i]][e]) for e in cols) for i in range(self.N)) + "\n"
        out = subprocess.run(["./le128"], input=inp, capture_output=True, text=True, check=True).stdout.split("\n")
        res = []
        for l in out:
            if l and not l.startswith("COUNT"):
                res.append(tuple(tuple(cols[p] for p in range(len(cols)) if l[p] == str(i)) for i in range(self.N)))
        return res, rounded

    def slack(self, bund, w):
        m_ = 1e9
        for i in range(self.N):
            if len(bund[i]) >= 2:
                wi = w[self.typ[i]]
                r_ = sum(wi[e] for e in bund[i]) - min(wi[e] for e in bund[i])
                for j in range(self.N):
                    if j != i:
                        m_ = min(m_, sum(wi[e] for e in bund[j]) - r_)
        return m_

    def prepare_lemma2(self):
        if not self.lemma2:
            return
        import itertools as it_
        for size in (2, 3):
            for A in it_.combinations(range(self.T), size):
                if len(set(self.pins[t] for t in A)) == size:
                    self.multi_sets.append(A)

    def read_pool(self):
        # take over the clauses that other runs of the same case and canonical form have written (their
        # certificate files); every line is re-parsed and its clause rebuilt here, and is copied to this
        # run's own certificate, which stays self-contained
        import glob
        added = 0
        for p in sorted(glob.glob(self.pool_glob)):
            if os.path.abspath(p) == os.path.abspath(self.log + ".clauses"):
                continue
            try:
                with open(p, "rb") as fh:
                    fh.seek(self.pool_pos.get(p, 0))
                    data = fh.read()
            except OSError:
                continue
            cut = data.rfind(b"\n")
            if cut < 0:
                continue
            self.pool_pos[p] = self.pool_pos.get(p, 0) + cut + 1
            for line in data[:cut].decode().split("\n"):
                added += self.take_pool_line(line)
        return added

    def take_pool_line(self, line):
        parts = line.split()
        if len(parts) != 2:
            return 0
        tag, body = parts
        bund = tuple(tuple(int(x) for x in b_.split(",")) if b_ else () for b_ in body.split(";"))
        if len(bund) != self.N:
            return 0
        got = sorted(e for b_ in bund for e in b_)
        if tag == "full":
            bund = self.kcanon(bund)
            line = "full " + ";".join(",".join(map(str, x)) for x in bund)
            key = ("full", self.canon(bund))
            if key in self.used or got != list(range(self.M)):
                return 0
            self.used.add(key); self.s.add(self.clause(bund)); self.f.write(line + "\n")
            return 1
        if tag.startswith("lemma-") and self.lemma:
            e = int(tag[6:])
            key = ("lem", e, self.canon(bund))
            ok = got == [x for x in range(self.M) if x != e] and any(
                self.pins[self.typ[i]] == e and len(bund[i]) <= 1 for i in range(self.N))
            if key in self.used or not ok:
                return 0
            self.used.add(key); self.s.add(self.clause(bund, removed=e)); self.f.write(line + "\n")
            return 1
        return 0

    def add_full_clauses(self, rows, allocs):
        fresh = {}
        for b in allocs:
            b = self.kcanon(b)
            key = ("full", self.canon(b))
            if key not in self.used and key not in fresh:
                fresh[key] = b
        chosen = list(fresh.items())
        if self.pick and len(chosen) > self.K:
            # keep the K allocations that are EFX with the largest margin at this model: their clauses cut most
            w = [[v / float(sum(r)) for v in r] for r in rows]
            chosen.sort(key=lambda kb: -self.slack(kb[1], w))
            chosen = chosen[:self.K]
        for key, b in chosen:
            self.used.add(key); self.s.add(self.clause(b))
            self.f.write("full " + ";".join(",".join(map(str, x)) for x in b) + "\n")
        return len(chosen)

    def add_lemma_clauses(self, rows):
        newl = 0
        seen = set()
        for i in range(self.N):
            t = self.typ[i]
            if t in seen:
                continue
            seen.add(t)
            cols = [e for e in range(self.M) if e != self.pins[t]]
            la, _ = self.run_le(rows, cols, i, max(20, self.K // 8))
            for b in la:
                b = self.kcanon(b)
                key = ("lem", self.pins[t], self.canon(b))
                if key in self.used:
                    continue
                self.used.add(key); self.s.add(self.clause(b, removed=self.pins[t])); newl += 1
                self.f.write("lemma-%d " % self.pins[t] + ";".join(",".join(map(str, x)) for x in b) + "\n")
        if self.lemma2:
            # several insertions at once (H11): agents with pairwise different pinned chores E, each holding
            # at most one chore in an EFX allocation of M - E, give an EFX allocation of M. So every such
            # allocation of M - E is not EFX on M - E.
            for A in self.multi_sets:
                E = sorted(self.pins[t] for t in A)
                cols = [e for e in range(self.M) if e not in E]
                mask = sum(1 << self.typ.index(t) for t in A)
                la, _ = self.run_le(rows, cols, 100 + mask, max(20, self.K // 8))
                for b in la:
                    key = ("lem2", tuple(E), self.canon(b))
                    if key in self.used:
                        continue
                    self.used.add(key); self.s.add(self.clause(b)); newl += 1
                    self.f.write("lemma2-%s " % ".".join(map(str, E)) + ";".join(",".join(map(str, x)) for x in b) + "\n")
        return newl

    def loop(self):
        """The counterexample-guided loop; returns (verdict, iterations, lemma clauses)."""
        t0 = self.t0 = time.time()
        self.f = open(self.log + ".clauses", "w")
        it = 0
        nlem = 0
        verdict = "TIMEOUT"
        allcols = list(range(self.M))
        while time.time() - t0 < self.budget:
            it += 1
            if self.pool_glob:
                np_ = self.read_pool()
                if np_:
                    print("pool: %d clauses taken from other runs, clauses=%d" % (np_, len(self.used)), flush=True)
            self.s.set("timeout", int(max(1.0, self.budget - (time.time() - t0)) * 1000))
            t1 = time.time()
            r = self.s.check()
            dt = time.time() - t1
            if r == z3.unsat:
                verdict = "UNSAT"
                break
            if r != z3.sat:
                verdict = "UNKNOWN(%s)" % self.s.reason_unknown()
                break
            rows = self.model_rows(None if self.use_yices else self.s.model())
            allocs, rounded = self.run_le(rows, allcols, -1, self.LIST if self.pick else self.K)
            new = self.add_full_clauses(rows, allocs)
            # CEGAR_NBR=n: also add the clauses of the EFX allocations of n random perturbations of the model
            # (identical chores stay identical). Any allocation's clause is a valid constraint, so this is sound;
            # it only makes each solver call exclude a neighbourhood instead of a point.
            nbr = int(os.environ.get("CEGAR_NBR", "0"))
            extra = 0
            if nbr and allocs:
                import random as _rnd
                eps = float(os.environ.get("CEGAR_NBR_EPS", "0.02"))
                self.kcanon(allocs[0])
                block_of = {}
                for bi, blk in enumerate(self._blocks):
                    for e_ in blk:
                        block_of[e_] = bi
                for _ in range(nbr):
                    prow = []
                    for r_ in rows:
                        tot = float(sum(r_)) or 1.0
                        fac = {}
                        pr = []
                        for e_, v_ in enumerate(r_):
                            key_ = ("b", block_of[e_]) if e_ in block_of else ("e", e_)
                            if key_ not in fac:
                                fac[key_] = 1.0 + eps * _rnd.uniform(-1, 1)
                            pr.append(max(0, int(round(v_ / tot * fac[key_] * 10**9))))
                        prow.append(pr)
                    pa, _r = self.run_le(prow, allcols, -1, self.K)
                    extra += self.add_full_clauses(prow, pa)
            newl = self.add_lemma_clauses(rows) if self.lemma and allocs else 0
            nlem += newl
            self.f.flush()
            print("iter=%d check=%.1fs efx_listed=%d new=%d lemma_new=%d clauses=%d atoms=%d t=%.0fs%s%s" % (
                it, dt, len(allocs), new, newl, len(self.used), len(self.atoms), time.time() - t0,
                " (rounded)" if rounded else "", " nbr_new=%d" % extra if nbr else ""), flush=True)
            if (os.environ.get("CEGAR_BOX") or os.environ.get("CEGAR_MODELMAX")) and not rounded and \
                    0 < len(allocs) <= int(os.environ.get("CEGAR_MODELMAX", "12")):
                # searches only: a model with very few EFX allocations, as a centre for the next box (ls/boxq.py)
                print("NEARMODEL c=%d " % len(allocs) + ";".join(" ".join(map(str, r)) for r in rows), flush=True)
            if new == 0 and newl == 0:
                if not allocs and not rounded:
                    verdict = "SAT"
                    print("INSTANCE types=%s | " % self.types_arg + " ; ".join(" ".join(map(str, r)) for r in rows),
                          flush=True)
                else:
                    verdict = "STUCK"
                break
        return verdict, it, nlem

    def report(self, verdict, it, nlem):
        print("VERDICT N=%d M=%d types=%s pins=%s lemma=%d import_cuts=%d %s iterations=%d clauses=%d lemma_clauses=%d atoms=%d seconds=%.0f%s" % (
            self.N, self.M, self.types_arg, self.pins_arg, (2 if self.lemma2 else 1) if self.lemma else 0, self.ncut,
            verdict, it, len(self.used), nlem, len(self.atoms), time.time() - self.t0,
            " cube=" + self.cube if self.cube else ""), flush=True)
        if self.use_yices:
            print("SOLVER yices-smt2 --incremental (Yices 2)", flush=True)
        elif verdict == "UNSAT" and len(self.used) < 20000:
            open(self.log + ".smt2", "w").write("(set-logic QF_LRA)\n" + self.s.to_smt2())


def main():
    run = Run(sys.argv)
    run.add_rows_and_pins()
    run.add_search_restrictions()
    run.add_sorting()
    run.add_cube()
    run.add_box()
    run.add_kinds()
    run.add_import_cuts()
    run.prepare_lemma2()
    verdict, it, nlem = run.loop()
    run.report(verdict, it, nlem)


main()
```
