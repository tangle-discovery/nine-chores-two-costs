# boxrun3.py

```python
#!/usr/bin/env python3
"""boxrun3.py NEARLOG WIDTH BUDGET OUTDIR: like boxrun.py for a three-type run (types 1,1,2): the box is around
(a, b, c, c) and is searched for a four-distinct-agent instance with no EFX allocation."""
import os, subprocess, sys, time, hashlib
nearlog, width, budget, outdir = sys.argv[1:5]
os.makedirs(outdir, exist_ok=True)
seen = set()
for line in open(nearlog):
    if not line.startswith("NEARMODEL"):
        continue
    head, body = line.strip().split(" ", 2)[1], line.strip().split(" ", 2)[2]
    rows = [r.split() for r in body.split(";")]
    key = hashlib.sha1(body.encode()).hexdigest()[:10]
    log = os.path.join(outdir, "box3_%s_w%s" % (key, width.replace("/", "_")))
    if key in seen or (os.path.exists(log + ".log") and "VERDICT" in open(log + ".log").read()):
        continue
    seen.add(key)
    box = width + "|" + "|".join(",".join(r) for r in (rows[0], rows[1], rows[2], rows[2]))
    env = dict(os.environ, CEGAR_BOX=box, CEGAR_BOXADD="1", CEGAR_NOSORT="1")
    env.pop("CEGAR_MODELMAX", None)
    t0 = time.time()
    with open(log + ".log", "w") as f:
        subprocess.run([sys.executable, "cegar2b.py", "4", "9", "1,1,1,1", "none", budget, log], stdout=f, stderr=subprocess.STDOUT, env=env)
    v = [l for l in open(log + ".log") if l.startswith("VERDICT")]
    print(key, head, "w=" + width, "%.0fs" % (time.time() - t0), v[-1].split()[7] if v else "NOVERDICT", v[-1].split()[9] if v else "", flush=True)
    for l in open(log + ".log"):
        if l.startswith("INSTANCE"):
            print("   ", l.strip(), flush=True)
```
