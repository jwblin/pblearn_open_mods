---
id: intro_pfs_practice.while_loops_intermed22
type: code
title: Splitting checkpoints into descent and ascent totals for a diver
teaches: while_loops_intermed
requires: while_loops_basic
---
The diver's depth gauge is checked at `10` checkpoints. Every checkpoint that's a multiple of `3` is a steep descent of `45` ft; every other even-numbered checkpoint is a gentle descent of `15` ft; every odd-numbered checkpoint that isn't a multiple of `3` is a ascent of `10` ft. Assign `checkpoint` the value `0`, `descent_total` the value `0`, `ascent_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `checkpoint` is below `10`: add `1` to `checkpoint`; if `checkpoint` is evenly divisible by `3`, add `45` to `descent_total` and add `1` to `steep_count`; otherwise, if `checkpoint` is evenly divisible by `2`, add `15` to `descent_total`; otherwise add `10` to `ascent_total`. Print `descent_total`, then `ascent_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
195
30
3
```

```tests
assert checkpoint == 10
assert descent_total == 195
assert ascent_total == 30
assert steep_count == 3
```

```solution
checkpoint = 0
descent_total = 0
ascent_total = 0
steep_count = 0
while checkpoint < 10:
    checkpoint += 1
    if checkpoint % 3 == 0:
        descent_total += 45
        steep_count += 1
    elif checkpoint % 2 == 0:
        descent_total += 15
    else:
        ascent_total += 10
print(descent_total)
print(ascent_total)
print(steep_count)
```
