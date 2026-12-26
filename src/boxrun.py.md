# boxrun.py

```python
#!/usr/bin/env python3
"""boxrun.py NEARLOG WIDTH BUDGET OUTDIR [MAXC]: for every NEARMODEL line of a two-type run (types 2,2), search the
additive box of half-width WIDTH (share of a row) around (a, a, b, b) for a four-distinct-agent instance with no
EFX allocation (cegar2b.py, types 1,1,1,1, no pins, no sorting: the labeling is fixed by the box)."""
import os, subprocess, sys, time, hashlib
nearlog, width, budget, outdir = sys.argv[1], sys.argv[2], sys.argv[3], sys.argv[4]
maxc = int(sys.argv[5]) if len(sys.argv) > 5 else 10**9
os.makedirs(outdir, exist_ok=True)
seen = set()
for line in open(nearlog):
    if not line.startswith("NEARMODEL"):
        continue
    head, body = line.strip().split(" ", 2)[1], line.strip().split(" ", 2)[2]
    cnt = int(head.split("=")[1])
    if cnt > maxc:
        continue
    rows = [r.split() for r in body.split(";")]
    key = hashlib.sha1(body.encode()).hexdigest()[:10]
    if key in seen:
        continue
    seen.add(key)
    box = width + "|" + "|".join(",".join(r) for r in (rows[0], rows[0], rows[1], rows[1]))
    log = os.path.join(outdir, "box_%s_w%s" % (key, width.replace("/", "_")))
    env = dict(os.environ, CEGAR_BOX=box, CEGAR_BOXADD="1", CEGAR_NOSORT="1")
    env.pop("CEGAR_MODELMAX", None)
    if os.path.exists(log + ".log") and "VERDICT" in open(log + ".log").read():
        continue
    t0 = time.time()
    with open(log + ".log", "w") as f:
        subprocess.run([sys.executable, "cegar2b.py", "4", "9", "1,1,1,1", "none", budget, log], stdout=f, stderr=subprocess.STDOUT, env=env)
    v = [l for l in open(log + ".log") if l.startswith("VERDICT")]
    print(key, "c=%d" % cnt, "%.0fs" % (time.time() - t0), v[-1].split()[7] if v else "NOVERDICT", v[-1].split()[9] if v else "", flush=True)
    for l in open(log + ".log"):
        if l.startswith("INSTANCE"):
            print("   ", l.strip(), flush=True)
```
