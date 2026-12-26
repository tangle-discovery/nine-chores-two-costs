# sweep_kinds.py

```python
#!/usr/bin/env python3
"""sweep_kinds.py TYPES KMIN KMAX BUDGET OUTDIR: run cegar2.py on every composition of 9 chores into K blocks of identical chores."""
import itertools, os, subprocess, sys, time
types, kmin, kmax, budget, outdir = sys.argv[1], int(sys.argv[2]), int(sys.argv[3]), sys.argv[4], sys.argv[5]
M = 9
os.makedirs(outdir, exist_ok=True)
def comps(m, k):
    for cuts in itertools.combinations(range(1, m), k - 1):
        b = [0] + list(cuts) + [m]
        yield [b[i + 1] - b[i] for i in range(k)]
for K in range(kmin, kmax + 1):
    for comp in comps(M, K):
        tag = types.replace(",", "") + "_k" + "-".join(map(str, comp))
        log = os.path.join(outdir, tag)
        if os.path.exists(log + ".log") and "VERDICT" in open(log + ".log").read():
            continue
        env = dict(os.environ, CEGAR_KINDS=",".join(map(str, comp)))
        t0 = time.time()
        with open(log + ".log", "w") as f:
            subprocess.run([sys.executable, "cegar2.py", "4", str(M), types, "none", budget, log], stdout=f, stderr=subprocess.STDOUT, env=env)
        v = [l for l in open(log + ".log") if l.startswith("VERDICT")]
        print(tag, "%.0fs" % (time.time() - t0), v[-1].split()[7] if v else "NOVERDICT", flush=True)
        for l in open(log + ".log"):
            if l.startswith("INSTANCE"):
                print("   ", l.strip(), flush=True)
```
