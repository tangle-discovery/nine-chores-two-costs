# run_samples.sh

```bash
#!/usr/bin/env bash
# 9-chore symmetric families, 300,000 samples each
for fam in "V4:A3,h1,h1,h1" "V4:A3,h1,h2,h3" "V4:A3,h1,h1,h2" "V4:A3,r,h1" "V4:A3,r,f,f" "Z4:A3,r,h1" "Z4:A3,r,f,f" \
           "V4:r,r,f" "Z4:r,r,f" "V4:r,h1,h2,f" "V4:r,h1,h1,f" "Z4:r,h1,h1,f" "V4:h1,h2,h3,f,f,f" "V4:h1,h1,h2,h3,f" "V4:h1,h1,h2,h2,f" \
           "V4:A2,r,h1,f" "Z4:A2,r,h1,f" "V4:A2,h1,h2,h3,f" "V4:A2,r,f,f,f" "V4:A2,h1,h1,h2,f" "V4:A2,A2,r,f" "V4:A2,A2,h1,h2,f" "V4:A3,A2,r" "V4:A3,A2,h1,h2" "V4:A3,A3,h1,f"; do
  python sample_sym.py "$fam" 300000 5 | tail -4 | cut -c1-220
done
```
