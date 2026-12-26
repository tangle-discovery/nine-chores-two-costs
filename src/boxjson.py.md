# boxjson.py

```python
#!/usr/bin/env python3
"""boxjson.py JSONL N M TYPES WIDTH BUDGET OUTDIR [FIRST LAST]: for every line of a slp.py output file (a cost matrix,
one row per agent type), search the additive box of half-width WIDTH around it for an instance with no EFX
allocation (cegar2b.py with the same TYPES, no pins, no sorting)."""
import json, os, subprocess, sys, time
path, N, M, types, width, budget, outdir = sys.argv[1:8]
first = int(sys.argv[8]) if len(sys.argv) > 8 else 0
last = int(sys.argv[9]) if len(sys.argv) > 9 else 10**9
os.makedirs(outdir, exist_ok=True)
base = os.path.basename(path).replace(".jsonl", "")
for k, line in enumerate(open(path)):
    if k < first or k > last:
        continue
    d = json.loads(line)
    rows = [[max(0, int(round(v * 10**6))) for v in r] for r in d["C"]]
    box = width + "|" + "|".join(",".join(map(str, r)) for r in rows)
    log = os.path.join(outdir, "bj_%s_%d_w%s" % (base, k, width.replace("/", "_")))
    env = dict(os.environ, CEGAR_BOX=box, CEGAR_BOXADD="1", CEGAR_NOSORT="1")
    t0 = time.time()
    with open(log + ".log", "w") as f:
        subprocess.run([sys.executable, "cegar2b.py", N, M, types, "none", budget, log], stdout=f, stderr=subprocess.STDOUT, env=env)
    v = [l for l in open(log + ".log") if l.startswith("VERDICT")]
    print(base, k, "f=%.2g" % d["f"], "%.0fs" % (time.time() - t0), v[-1].split()[7] if v else "NOVERDICT", v[-1].split()[9] if v else "", flush=True)
    for l in open(log + ".log"):
        if l.startswith("INSTANCE"):
            print("   ", l.strip(), flush=True)
```
