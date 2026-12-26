# sample_sym.py

```python
#!/usr/bin/env python3
"""sample_sym.py FAMILY NSAMPLES SEED: random integer instances with 4 distinct agents and 9 chores that are invariant
under a group acting regularly on the agents (V4: agent index XOR, Z4: agent index + 1 mod 4), decided exactly by
./efxk. Chores are given as orbits: "r" regular orbit of 4 (cost of chore g for agent i is w[g op i]), "h1","h2","h3"
orbit of 2 (cost depends on a character of i; for Z4 only "h1" = parity), "f" a chore with one cost for everybody,
"A3" / "A2" three / two identical chores with one cost for everybody. FAMILY = group:orbits, e.g. V4:A3,h1,h2,h3 .
Prints instances with no EFX allocation. A probe, not a proof."""
import random, subprocess, sys, time
fam, n, seed = sys.argv[1], int(sys.argv[2]), int(sys.argv[3])
group, orbs = fam.split(":")
orbs = orbs.split(",")
random.seed(seed)
def val():
    m = random.random()
    if m < 0.45:
        return random.randint(1, 1000)
    if m < 0.9:
        return max(1, int(round(10 ** random.uniform(0, 3.2))))
    return random.choice([1, 2, 5, 10, 20, 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 1000])
def char(kind, i):
    if group == "Z4":
        return i & 1
    return {"h1": i & 1, "h2": (i >> 1) & 1, "h3": (i & 1) ^ ((i >> 1) & 1)}[kind]
def instance():
    cols, mult = [], []          # cols[k][i] = cost of kind k for agent i
    for o in orbs:
        if o == "r":
            w = [val() for _ in range(4)]
            for g in range(4):
                cols.append([w[(g ^ i) if group == "V4" else (g - i) % 4] for i in range(4)]); mult.append(1)
        elif o in ("h1", "h2", "h3"):
            w = [val(), val()]
            for p in range(2):
                cols.append([w[p ^ char(o, i)] for i in range(4)]); mult.append(1)
        elif o == "f":
            v = val(); cols.append([v] * 4); mult.append(1)
        elif o in ("A3", "A2"):
            v = val() if random.random() < 0.3 else 1000
            cols.append([v] * 4); mult.append(int(o[1]))
    assert sum(mult) == 9, fam
    K = len(cols)
    return "4 %d ; 1 1 1 1 ; %s ; %s" % (K, " ".join(map(str, mult)), " ; ".join(" ".join(str(cols[k][i]) for k in range(K)) for i in range(4)))
t0 = time.time(); hits = 0; done = 0
while done < n:
    b = min(50000, n - done)
    L = [instance() for _ in range(b)]
    out = subprocess.run(["./efxk"], input="\n".join(L) + "\n", capture_output=True, text=True).stdout.split("\n")
    for i, o in enumerate(out):
        if o.startswith("NONE"):
            hits += 1; print("HIT", L[i], flush=True)
    done += b
print("SAMPLED family=%s n=%d hits=%d seconds=%.0f" % (fam, n, hits, time.time() - t0), flush=True)
```
