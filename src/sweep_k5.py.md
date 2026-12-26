# sweep_k5.py

```python
#!/usr/bin/env python3
"""sweep_k5.py BUDGET OUTDIR: cegar2b.py (identical-chore de-duplication) on four distinct agents and every
composition of 9 chores into 5 blocks of identical chores, those whose largest block has 3 chores first, then 2, then the rest."""
import itertools, os, subprocess, sys, time
budget, outdir = sys.argv[1], sys.argv[2]
M, K = 9, 5
comps = []
for cuts in itertools.combinations(range(1, M), K - 1):
    b = [0] + list(cuts) + [M]
    comps.append([b[i + 1] - b[i] for i in range(K)])
comps.sort(key=lambda c: ({3: 0, 2: 1}.get(max(c), 2), c))
for comp in comps:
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
