# calibrate.sh

```bash
#!/usr/bin/env bash
# Check the EFX search against cases with public answers.
# Usage: ./calibrate.sh [--full]   (C1 only by default, about a minute; --full adds C2, about 10 to 20 minutes on one core)
set -euo pipefail
here="$(cd "$(dirname "$0")" && pwd)"
cd "$here"
g++ -O2 -std=c++17 -o le128 le128.cpp
g++ -O2 -std=c++17 -o efxk efxk.cpp
python3 -c "import z3" 2>/dev/null || pip install --quiet z3-solver
mkdir -p cal

# C1: 4 agents, 10 chores, two pairs, kinds 3,1,3,3. Expected: SAT (an instance with no EFX allocation).
CEGAR_KINDS=3,1,3,3 python3 cegar2.py 4 10 2,2 none 600 cal/c1 > cal/c1.log 2>&1 || true
grep -q "VERDICT .* SAT " cal/c1.log || { echo "C1 FAIL: expected SAT"; tail -3 cal/c1.log; exit 1; }
line="$(grep '^INSTANCE' cal/c1.log | tail -1)"

# Expand the per-type rows to one row per agent, make costs positive (double, zeros to 1), and decide the result
# with two tools that share no code: efx_lead.py (all 4^10 allocations) and efxk (count tables).
python3 - "$line" <<'PY'
import json, sys
head, rows = sys.argv[1].split("|", 1)
sizes = [int(x) for x in head.split("types=")[1].split(",")]
rows = [[int(v) for v in r.split()] for r in rows.split(";")]
pos = [[2 * v if v else 1 for v in r] for r in rows]
agents = [r for r, k in zip(pos, sizes) for _ in range(k)]
json.dump({"costs": agents}, open("cal/c1.json", "w"))
m = len(pos[0])
with open("cal/c1.efxk", "w") as f:
    f.write("%d %d ; %s ; %s ; %s\n" % (len(pos), m, " ".join(map(str, sizes)), " ".join(["1"] * m),
                                         " ; ".join(" ".join(map(str, r)) for r in pos)))
    for drop in range(m):  # one-chore-removed controls: each must have an EFX allocation (KMS: at most 2n chores)
        sub = [[v for e, v in enumerate(r) if e != drop] for r in pos]
        f.write("%d %d ; %s ; %s ; %s\n" % (len(sub), m - 1, " ".join(map(str, sizes)), " ".join(["1"] * (m - 1)),
                                             " ; ".join(" ".join(map(str, r)) for r in sub)))
PY
lead="$(python3 -I efx_lead.py cal/c1.json)"
efxk_out="$(./efxk < cal/c1.efxk)"
echo "$lead"
echo "$efxk_out" | head -1
echo "$lead" | grep -q "efx_allocations=0$" || { echo "C1 FAIL: efx_lead.py found an EFX allocation of the positive instance"; exit 1; }
echo "$efxk_out" | head -1 | grep -q "^NONE" || { echo "C1 FAIL: efxk found an EFX allocation"; exit 1; }
[ "$(echo "$efxk_out" | tail -n +2 | grep -c '^EFX')" -eq 10 ] || { echo "C1 FAIL: a one-chore-removed control has no EFX allocation"; exit 1; }
echo "C1 PASS: SAT, both deciders find no EFX allocation, all 10 one-chore-removed controls have one"

if [ "${1:-}" = "--full" ]; then
  # C2: 3 agents, 8 chores, distinct pinned cheapest chores. Expected: UNSAT (Zhang's theorem).
  CEGAR_LEMMA=1 python3 cegar2.py 3 8 1,1,1 0,1,2 3600 cal/c2 > cal/c2.log 2>&1 || true
  grep -q "VERDICT .* UNSAT " cal/c2.log || { echo "C2 FAIL: expected UNSAT"; tail -3 cal/c2.log; exit 1; }
  python3 verify.py 3 8 1,1,1 0,1,2 cal/c2.clauses full+lemma | tail -1
  echo "C2 PASS: UNSAT; see the verify.py line above for the second encoding"
fi
```
