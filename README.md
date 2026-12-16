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
and, for the hard semiprimes, Pollard p-1 stage-1 chunks (exponents
evaluated by C `pow`) interleaved with resumable Pollard rho (Brent's
cycle search, batched gcd, accumulator reduced every 4 steps). Output is fully deterministic.

Run it with:

```sh
python3 -P -s main.py   # reads /input/<id>.in, writes /output/<id>.out
```

MIT licensed.
