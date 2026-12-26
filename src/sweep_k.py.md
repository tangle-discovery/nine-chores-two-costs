# sweep_k.py

```python
#!/usr/bin/env python3
"""sweep_k.py BUDGET OUTDIR [K [PARITY]]: cegar2b.py (identical-chore de-duplication) on four distinct agents and every
composition of 9 chores into K blocks (third argument, default 5) of identical chores, those whose largest block has 3 chores first, then 2, then the rest."""
import itertools, os, subprocess, sys, time
budget, outdir = sys.argv[1], sys.argv[2]
KARG = int(sys.argv[3]) if len(sys.argv) > 3 else 5
PARITY = int(sys.argv[4]) if len(sys.argv) > 4 else None   # optional: only every second composition (0 or 1)
M, K = 9, KARG
comps = []
for cuts in itertools.combinations(range(1, M), K - 1):
    b = [0] + list(cuts) + [M]
    comps.append([b[i + 1] - b[i] for i in range(K)])
comps.sort(key=lambda c: ({3: 0, 2: 1}.get(max(c), 2), c))
if PARITY == -1:
    comps.reverse()          # second pass in reverse order
for idx, comp in enumerate(comps):
    if PARITY in (0, 1) and idx % 2 != PARITY:
        continue
    tag = "1111_k" + "-".join(map(str, comp))
    log = os.path.join(outdir, tag)
    if os.path.exists(log + ".log") and "VERDICT" in open(log + ".log").read():
        continue
    env = dict(os.environ, CEGAR_KINDS=",".join(map(str, comp)))
    t0 = time.time()
    with open(log + ".log", "w") as f:
        subprocess.run([sys.executable, "cegar2b.py", "4", str(M), "1,1,1,1", "none", budget, log], stdout=f, stderr=subprocess.STDOUT, env=env)
    v = [l for l in open(log + ".log") if l.startswith("VERDICT")]
    print(tag, "%.0fs" % (time.time() - t0), v[-1].split()[7] if v else "NOVERDICT", flush=True)
    for l in open(log + ".log"):
        if l.startswith("INSTANCE"):
            print("   ", l.strip(), flush=True)
```
