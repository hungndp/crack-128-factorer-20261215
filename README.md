# Crack 128 Big Numbers: Fastest Python Factorer

[![make.fun competition](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/competitions/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/hungndp/crack-128-factorer-20261215/rank.svg)](https://make.fun/competitions/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/hungndp/crack-128-factorer-20261215/reward.svg)](https://make.fun/competitions/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Entry for the [make.fun competition](https://make.fun/competitions/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
"Crack 128 Big Numbers: Fastest Python Factorer": write the prime factors
of up to 128 integers below 2^62, least CPU time wins.

`main.py` (pure stdlib, no dependencies) reads the single test file in
`/input/<id>.in` and writes one line of non-decreasing prime factors per
number to `/output/<id>.out`. The pipeline is built for speed at every
stage: direct trial division to 100, one primorial gcd for the primes in
(100, 1000], perfect-square/cube checks, deterministic Miller-Rabin for
< 2^64 (the proven 7-base set), a Bernstein-style batch gcd that strips
every prime factor up to 100000 from all remaining composites at once,
and, for the hard semiprimes, a grouped splitter: composites are
processed in coprime groups of four sharing one walk modulo the product
of their remainders (CRT-combined), so Pollard p-1 stage-1 chunks
(exponents evaluated by C `pow`, to B = 4000), p-1 stage-2 prime
segments (to q = 60000, gap-power walk with batched gcd) and Brent rho
bursts (batched gcd, accumulator reduced every 4 steps) each cost about
2.7x one number for four. Rounds alternate cheap segments with doubling
rho bursts and regroup the survivors. Output is fully deterministic.

Run it with:

```sh
python3 -P -s main.py   # reads /input/<id>.in, writes /output/<id>.out
```

MIT licensed.
