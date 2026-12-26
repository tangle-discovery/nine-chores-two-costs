# cvc5run.py

```python
#!/usr/bin/env python3
"""cvc5run.py FILE.smt2: run cvc5 on an SMT-LIB file and print its answer and the time."""
import sys
import time

import cvc5

t0 = time.time()
tm = cvc5.TermManager()
slv = cvc5.Solver(tm)
sm = cvc5.SymbolManager(tm)
p = cvc5.InputParser(slv, sm)
p.setFileInput(cvc5.InputLanguage.SMT_LIB_2_6, sys.argv[1])
ans = []
while True:
    cmd = p.nextCommand()
    if cmd.isNull():
        break
    r = str(cmd.invoke(slv, sm)).strip()
    if r:
        ans.append(r)
print("CVC5 %s result=%s seconds=%.0f" % (sys.argv[1], ",".join(ans), time.time() - t0), flush=True)
```
