# samples.log

Random sampling of symmetric families with exact decisions by efxk, with its calibration on 10 chores.

```text
== 9 chores: symmetric families with four different cost functions; 300,000 random integer instances each, decided by ./efxk (./run_samples.sh, sample_sym.py seed 5) ==
SAMPLED family=V4:A3,h1,h1,h1 n=300000 hits=0 seconds=44
SAMPLED family=V4:A3,h1,h2,h3 n=300000 hits=0 seconds=47
SAMPLED family=V4:A3,h1,h1,h2 n=300000 hits=0 seconds=49
SAMPLED family=V4:A3,r,h1 n=300000 hits=0 seconds=41
SAMPLED family=V4:A3,r,f,f n=300000 hits=0 seconds=47
SAMPLED family=Z4:A3,r,h1 n=300000 hits=0 seconds=40
SAMPLED family=Z4:A3,r,f,f n=300000 hits=0 seconds=46
SAMPLED family=V4:r,r,f n=300000 hits=0 seconds=111
SAMPLED family=Z4:r,r,f n=300000 hits=0 seconds=125
SAMPLED family=V4:r,h1,h2,f n=300000 hits=0 seconds=130
SAMPLED family=V4:r,h1,h1,f n=300000 hits=0 seconds=133
SAMPLED family=Z4:r,h1,h1,f n=300000 hits=0 seconds=127
SAMPLED family=V4:h1,h2,h3,f,f,f n=300000 hits=0 seconds=146
SAMPLED family=V4:h1,h1,h2,h3,f n=300000 hits=0 seconds=133
SAMPLED family=V4:h1,h1,h2,h2,f n=300000 hits=0 seconds=136
SAMPLED family=V4:A2,r,h1,f n=300000 hits=0 seconds=62
SAMPLED family=Z4:A2,r,h1,f n=300000 hits=0 seconds=57
SAMPLED family=V4:A2,h1,h2,h3,f n=300000 hits=0 seconds=71
SAMPLED family=V4:A2,r,f,f,f n=300000 hits=0 seconds=65
SAMPLED family=V4:A2,h1,h1,h2,f n=300000 hits=0 seconds=66
SAMPLED family=V4:A2,A2,r,f n=300000 hits=0 seconds=57
SAMPLED family=V4:A2,A2,h1,h2,f n=300000 hits=0 seconds=60
SAMPLED family=V4:A3,A2,r n=300000 hits=0 seconds=46
SAMPLED family=V4:A3,A2,h1,h2 n=300000 hits=0 seconds=57
SAMPLED family=V4:A3,A3,h1,f n=300000 hits=0 seconds=37

== 9 chores, first batch (sample_sym.py seed 3, 200,000 each) ==
SAMPLED family=V4:A3,h1,h2,h3 n=200000 hits=0
SAMPLED family=V4:A3,r,h1 n=200000 hits=0
SAMPLED family=V4:A3,r,f,f n=200000 hits=0
SAMPLED family=Z4:A3,r,h1 n=200000 hits=0
SAMPLED family=Z4:A3,r,f,f n=200000 hits=0
SAMPLED family=V4:A3,h1,h1,h2 n=200000 hits=0

== calibration on 10 chores (same sampler with the chore count check relaxed; 200,000 each, seed 3) ==
SAMPLED family=V4:A3,h1,h1,h1,f n=200000 hits=390 seconds=73
SAMPLED family=V4:A3,h1,h2,h3,f n=200000 hits=0 seconds=60
SAMPLED family=V4:A3,r,h1,f n=200000 hits=149 seconds=66
SAMPLED family=Z4:A3,r,h1,f n=200000 hits=148 seconds=75
SAMPLED family=V4:A3,h1,h1,h2,f n=200000 hits=0 seconds=72
SAMPLED family=V4:A3,r,f,f,f n=200000 hits=0 seconds=65
example hit, family V4:A3,r,h1,f (efxk input line: 4 types, 8 kinds; sizes; multiplicities; one row per agent):
4 8 ; 1 1 1 1 ; 3 1 1 1 1 1 1 1 ; 1000 49 920 20 700 696 2 462 ; 1000 920 49 700 20 2 696 462 ; 1000 20 700 49 920 696 2 462 ; 1000 700 20 920 49 2 696 462

== calibration of unsymmetric sampling on 10 chores (sample_kinds.py, kinds 3,1,3,3, seed 7) ==
SAMPLED types=2,2 kinds=3,1,3,3 n=200000 hits=3 seconds=17
SAMPLED types=1,1,2 kinds=3,1,3,3 n=200000 hits=0 seconds=20
SAMPLED types=1,1,1,1 kinds=3,1,3,3 n=200000 hits=0 seconds=20

== the example hit re-decided by three programs that share no code ==
efxk: NONE nodes=60617
efx_lead.py (all 4^10 allocations): hit10_fourtypes.json: agents=4 chores=10 efx_allocations=0
le128: COUNT 0

== sanity check of Theorem A: two cost functions, 9 chores, the kind structures nearest to the 10-chore counterexamples (sample_kinds.py, seed 11) ==
SAMPLED types=2,2 kinds=2,1,3,3 n=300000 hits=0 seconds=16
SAMPLED types=2,2 kinds=3,1,2,3 n=300000 hits=0 seconds=13
SAMPLED types=2,2 kinds=3,1,3,2 n=300000 hits=0 seconds=15
SAMPLED types=2,2 kinds=3,3,3 n=300000 hits=0 seconds=9
SAMPLED types=2,2 kinds=3,2,2,2 n=300000 hits=0 seconds=14
SAMPLED types=2,2 kinds=3,1,1,2,2 n=300000 hits=0 seconds=19
```
