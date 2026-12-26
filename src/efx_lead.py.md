# efx_lead.py

```python
"""Exhaustive EFX test for additive chores, written from the definition.

An allocation X_1..X_n of all chores is EFX when for every agent i with a
nonempty bundle, every chore g in X_i and every other agent j:
    c_i(X_i minus g) <= c_i(X_j).
The binding g is i's cheapest chore in X_i, so the test is
    c_i(X_i) - min_{g in X_i} c_i(g) <= min_{j != i} c_i(X_j).
Usage: python3 -I efx_lead.py <instance.json> [<instance.json> ...]
Each file holds {"costs": [[...] per agent], ...}; costs must be positive integers.
Prints the number of EFX allocations among all n^m allocations.
"""
import itertools
import json
import sys


def count_efx(costs):
    n, m = len(costs), len(costs[0])
    assert all(len(r) == m for r in costs)
    assert all(isinstance(c, int) and c > 0 for r in costs for c in r), "costs must be positive integers"
    found = 0
    for owner in itertools.product(range(n), repeat=m):
        # tot[i][j] = c_i(X_j); low[i] = cheapest chore of i in its own bundle
        tot = [[0] * n for _ in range(n)]
        low = [None] * n
        for g, j in enumerate(owner):
            for i in range(n):
                tot[i][j] += costs[i][g]
            c = costs[j][g]
            if low[j] is None or c < low[j]:
                low[j] = c
        ok = True
        for i in range(n):
            if low[i] is None:
                continue
            others = min(tot[i][j] for j in range(n) if j != i)
            if tot[i][i] - low[i] > others:
                ok = False
                break
        if ok:
            found += 1
    return found


for path in sys.argv[1:]:
    with open(path) as f:
        costs = json.load(f)["costs"]
    print(f"{path.rsplit('/', 1)[-1]}: agents={len(costs)} chores={len(costs[0])} efx_allocations={count_efx(costs)}")
```
