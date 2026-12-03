---
id: intro_pfs_practice.while_loops_intermed23
type: code
title: Splitting segments into climb and coast totals for a cyclist
teaches: while_loops_intermed
requires: while_loops_basic
---
The cyclist's cadence meter is checked at `11` segments. Every segment that's a multiple of `3` is a steep climb of `40` m; every other even-numbered segment is a gentle climb of `12` m; every odd-numbered segment that isn't a multiple of `3` is a coast of `10` m. Assign `segment` the value `0`, `climb_total` the value `0`, `coast_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `segment` is below `11`: add `1` to `segment`; if `segment` is evenly divisible by `3`, add `40` to `climb_total` and add `1` to `steep_count`; otherwise, if `segment` is evenly divisible by `2`, add `12` to `climb_total`; otherwise add `10` to `coast_total`. Print `climb_total`, then `coast_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
168
40
3
```

```tests
assert segment == 11
assert climb_total == 168
assert coast_total == 40
assert steep_count == 3
```

```solution
segment = 0
climb_total = 0
coast_total = 0
steep_count = 0
while segment < 11:
    segment += 1
    if segment % 3 == 0:
        climb_total += 40
        steep_count += 1
    elif segment % 2 == 0:
        climb_total += 12
    else:
        coast_total += 10
print(climb_total)
print(coast_total)
print(steep_count)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
