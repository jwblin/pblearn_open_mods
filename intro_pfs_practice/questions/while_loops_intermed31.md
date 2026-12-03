---
id: intro_pfs_practice.while_loops_intermed31
type: code
title: Splitting checkpoints into ascent and descent totals for a hiker
teaches: while_loops_intermed
requires: while_loops_basic
---
The hiker's altimeter is checked at `10` checkpoints. Every checkpoint that's a multiple of `3` is a steep ascent of `40` ft; every other even-numbered checkpoint is a gentle ascent of `10` ft; every odd-numbered checkpoint that isn't a multiple of `3` is a descent of `10` ft. Assign `checkpoint` the value `0`, `ascent_total` the value `0`, `descent_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `checkpoint` is below `10`: add `1` to `checkpoint`; if `checkpoint` is evenly divisible by `3`, add `40` to `ascent_total` and add `1` to `steep_count`; otherwise, if `checkpoint` is evenly divisible by `2`, add `10` to `ascent_total`; otherwise add `10` to `descent_total`. Print `ascent_total`, then `descent_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
160
30
3
```

```tests
assert checkpoint == 10
assert ascent_total == 160
assert descent_total == 30
assert steep_count == 3
```

```solution
checkpoint = 0
ascent_total = 0
descent_total = 0
steep_count = 0
while checkpoint < 10:
    checkpoint += 1
    if checkpoint % 3 == 0:
        ascent_total += 40
        steep_count += 1
    elif checkpoint % 2 == 0:
        ascent_total += 10
    else:
        descent_total += 10
print(ascent_total)
print(descent_total)
print(steep_count)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
