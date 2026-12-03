---
id: intro_pfs_practice.for_loops_intermed22
type: code
title: Splitting checkpoints into descent and ascent totals with a for loop
teaches: for_loops_intermed
requires: for_loops_basic
---
A diver checking depth checks their instrument at `9` checkpoints. Every checkpoint that's a multiple of `3` is a steep descent of `30` ft; every other even-numbered checkpoint is a gentle descent of `10` ft; every odd-numbered checkpoint that isn't a multiple of `3` is a ascent of `10` ft. Assign `descent_total` the value `0`, `ascent_total` the value `0`, and `steep_count` the value `0`. Using a `for` loop over `range(1, 10)`: if the checkpoint number is evenly divisible by `3`, add `30` to `descent_total` and add `1` to `steep_count`; otherwise, if it is evenly divisible by `2`, add `10` to `descent_total`; otherwise add `10` to `ascent_total`. Print `descent_total`, then `ascent_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
120
30
3
```

```tests
assert descent_total == 120
assert ascent_total == 30
assert steep_count == 3
```

```solution
descent_total = 0
ascent_total = 0
steep_count = 0
for checkpoint in range(1, 10):
    if checkpoint % 3 == 0:
        descent_total += 30
        steep_count += 1
    elif checkpoint % 2 == 0:
        descent_total += 10
    else:
        ascent_total += 10
print(descent_total)
print(ascent_total)
print(steep_count)
```
