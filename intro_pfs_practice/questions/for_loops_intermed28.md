---
id: intro_pfs_practice.for_loops_intermed28
type: code
title: Splitting legs into lift and sink totals with a for loop
teaches: for_loops_intermed
requires: for_loops_basic
---
A glider pilot logging lift checks their instrument at `12` legs. Every leg that's a multiple of `3` is a steep lift of `45` m; every other even-numbered leg is a gentle lift of `10` m; every odd-numbered leg that isn't a multiple of `3` is a sink of `10` m. Assign `lift_total` the value `0`, `sink_total` the value `0`, and `steep_count` the value `0`. Using a `for` loop over `range(1, 13)`: if the leg number is evenly divisible by `3`, add `45` to `lift_total` and add `1` to `steep_count`; otherwise, if it is evenly divisible by `2`, add `10` to `lift_total`; otherwise add `10` to `sink_total`. Print `lift_total`, then `sink_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
220
40
4
```

```tests
assert lift_total == 220
assert sink_total == 40
assert steep_count == 4
```

```solution
lift_total = 0
sink_total = 0
steep_count = 0
for leg in range(1, 13):
    if leg % 3 == 0:
        lift_total += 45
        steep_count += 1
    elif leg % 2 == 0:
        lift_total += 10
    else:
        sink_total += 10
print(lift_total)
print(sink_total)
print(steep_count)
```
