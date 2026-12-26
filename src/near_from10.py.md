# near_from10.py

```python
#!/usr/bin/env python3
"""near_from10.py NSAMPLES SEED OUT: sample two-type 10-chore instances (kinds 3,1,3,3) with no EFX allocation
(efxk), delete one chore in every way, count the EFX allocations of each 9-chore instance (le128), and write
NEARMODEL lines (count, two rows) sorted by count."""
import random, subprocess, sys
n, seed, out = int(sys.argv[1]), int(sys.argv[2]), sys.argv[3]
random.seed(seed)
def row():
    if random.random() < 0.5:
        return [random.randint(1, 100) for _ in range(4)]
    return [max(1, int(round(10 ** random.uniform(0, 2.7)))) for _ in range(4)]
L, R = [], []
for _ in range(n):
    r = [row(), row()]
    R.append(r)
    L.append("2 4 ; 2 2 ; 3 1 3 3 ; %s ; %s" % (" ".join(map(str, r[0])), " ".join(map(str, r[1]))))
res = subprocess.run(["./efxk"], input="\n".join(L) + "\n", capture_output=True, text=True).stdout.split("\n")
hits = [R[i] for i, o in enumerate(res) if o.startswith("NONE")]
print("hits", len(hits), flush=True)
mult = [3, 1, 3, 3]
lines = []
for r in hits:
    full = [[v for v, m in zip(row_, mult) for _ in range(m)] for row_ in r]
    for drop in (0, 3, 4, 7):                       # one chore of each kind
        rows = [[v for e, v in enumerate(fr) if e != drop] for fr in full]
        inp = "4 9 100000 -1\n" + "\n".join(" ".join(map(str, rows[t])) for t in (0, 0, 1, 1)) + "\n"
        o = subprocess.run(["./le128"], input=inp, capture_output=True, text=True).stdout.strip().split("\n")
        cnt = int(o[-1].split()[1])
        lines.append((cnt, "NEARMODEL c=%d %s;%s" % (cnt, " ".join(map(str, rows[0])), " ".join(map(str, rows[1])))))
lines.sort()
open(out, "w").write("\n".join(l for _, l in lines) + "\n")
print("written", len(lines), "min count", lines[0][0] if lines else None, flush=True)
```
