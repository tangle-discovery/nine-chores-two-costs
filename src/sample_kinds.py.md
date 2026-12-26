# sample_kinds.py

```python
#!/usr/bin/env python3
"""sample_kinds.py TYPES KINDS NSAMPLES SEED: random integer instances of the given agent-type sizes and chore-kind
multiplicities, decided exactly by ./efxk; prints the instances with no EFX allocation. A probe, not a proof."""
import random, subprocess, sys, time
sizes = [int(x) for x in sys.argv[1].split(",")]
mult = [int(x) for x in sys.argv[2].split(",")]
n, seed = int(sys.argv[3]), int(sys.argv[4])
random.seed(seed)
T, K = len(sizes), len(mult)
def row():
    mode = random.random()
    if mode < 0.4:
        return [random.randint(1, 100) for _ in range(K)]
    if mode < 0.8:
        return [max(1, int(round(10 ** random.uniform(0, 2.7)))) for _ in range(K)]
    return [random.choice([1, 2, 3, 5, 8, 13, 21, 34, 55, 89]) for _ in range(K)]
t0 = time.time()
hits = 0
done = 0
while done < n:
    b = min(100000, n - done)
    L = ["%d %d ; %s ; %s ; %s" % (T, K, " ".join(map(str, sizes)), " ".join(map(str, mult)),
                                    " ; ".join(" ".join(map(str, row())) for _ in range(T))) for _ in range(b)]
    out = subprocess.run(["./efxk"], input="\n".join(L) + "\n", capture_output=True, text=True).stdout.split("\n")
    for i, o in enumerate(out):
        if o.startswith("NONE"):
            hits += 1
            print("HIT", L[i], flush=True)
    done += b
print("SAMPLED types=%s kinds=%s n=%d hits=%d seconds=%.0f" % (sys.argv[1], sys.argv[2], n, hits, time.time() - t0), flush=True)
```
