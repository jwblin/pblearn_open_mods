---
id: intro_pfs_practice.while_loops_intermed12
type: code
title: Splitting checkpoints into descent and ascent totals for a diver
teaches: while_loops_intermed
requires: while_loops_basic
---
The diver's depth gauge is checked at `9` checkpoints. Every checkpoint that's a multiple of `3` is a steep descent of `30` ft; every other even-numbered checkpoint is a gentle descent of `10` ft; every odd-numbered checkpoint that isn't a multiple of `3` is a ascent of `10` ft. Assign `checkpoint` the value `0`, `descent_total` the value `0`, `ascent_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `checkpoint` is below `9`: add `1` to `checkpoint`; if `checkpoint` is evenly divisible by `3`, add `30` to `descent_total` and add `1` to `steep_count`; otherwise, if `checkpoint` is evenly divisible by `2`, add `10` to `descent_total`; otherwise add `10` to `ascent_total`. Print `descent_total`, then `ascent_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
120
30
3
```

```tests
assert checkpoint == 9
assert descent_total == 120
assert ascent_total == 30
assert steep_count == 3
```

```solution
checkpoint = 0
descent_total = 0
ascent_total = 0
steep_count = 0
while checkpoint < 9:
    checkpoint += 1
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
