---
id: intro_pfs_practice.for_loops_intermed21
type: code
title: Splitting checkpoints into ascent and descent totals with a for loop
teaches: for_loops_intermed
requires: for_loops_basic
---
A hiker checking altitude checks their instrument at `10` checkpoints. Every checkpoint that's a multiple of `3` is a steep ascent of `30` ft; every other even-numbered checkpoint is a gentle ascent of `12` ft; every odd-numbered checkpoint that isn't a multiple of `3` is a descent of `10` ft. Assign `ascent_total` the value `0`, `descent_total` the value `0`, and `steep_count` the value `0`. Using a `for` loop over `range(1, 11)`: if the checkpoint number is evenly divisible by `3`, add `30` to `ascent_total` and add `1` to `steep_count`; otherwise, if it is evenly divisible by `2`, add `12` to `ascent_total`; otherwise add `10` to `descent_total`. Print `ascent_total`, then `descent_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
138
30
3
```

```tests
assert ascent_total == 138
assert descent_total == 30
assert steep_count == 3
```

```solution
ascent_total = 0
descent_total = 0
steep_count = 0
for checkpoint in range(1, 11):
    if checkpoint % 3 == 0:
        ascent_total += 30
        steep_count += 1
    elif checkpoint % 2 == 0:
        ascent_total += 12
    else:
        descent_total += 10
print(ascent_total)
print(descent_total)
print(steep_count)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
