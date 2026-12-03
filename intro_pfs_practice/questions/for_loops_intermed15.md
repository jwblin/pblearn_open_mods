---
id: intro_pfs_practice.for_loops_intermed15
type: code
title: Splitting checkpoints into rise and fall totals with a for loop
teaches: for_loops_intermed
requires: for_loops_basic
---
A balloon pilot logging altitude checks their instrument at `9` checkpoints. Every checkpoint that's a multiple of `3` is a steep rise of `40` ft; every other even-numbered checkpoint is a gentle rise of `15` ft; every odd-numbered checkpoint that isn't a multiple of `3` is a fall of `10` ft. Assign `rise_total` the value `0`, `fall_total` the value `0`, and `steep_count` the value `0`. Using a `for` loop over `range(1, 10)`: if the checkpoint number is evenly divisible by `3`, add `40` to `rise_total` and add `1` to `steep_count`; otherwise, if it is evenly divisible by `2`, add `15` to `rise_total`; otherwise add `10` to `fall_total`. Print `rise_total`, then `fall_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
165
30
3
```

```tests
assert rise_total == 165
assert fall_total == 30
assert steep_count == 3
```

```solution
rise_total = 0
fall_total = 0
steep_count = 0
for checkpoint in range(1, 10):
    if checkpoint % 3 == 0:
        rise_total += 40
        steep_count += 1
    elif checkpoint % 2 == 0:
        rise_total += 15
    else:
        fall_total += 10
print(rise_total)
print(fall_total)
print(steep_count)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
