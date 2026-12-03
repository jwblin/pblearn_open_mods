---
id: intro_pfs_practice.while_loops_intermed28
type: code
title: Splitting legs into lift and sink totals for a glider
teaches: while_loops_intermed
requires: while_loops_basic
---
The glider's variometer is checked at `12` legs. Every leg that's a multiple of `3` is a steep lift of `40` m; every other even-numbered leg is a gentle lift of `15` m; every odd-numbered leg that isn't a multiple of `3` is a sink of `10` m. Assign `leg` the value `0`, `lift_total` the value `0`, `sink_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `leg` is below `12`: add `1` to `leg`; if `leg` is evenly divisible by `3`, add `40` to `lift_total` and add `1` to `steep_count`; otherwise, if `leg` is evenly divisible by `2`, add `15` to `lift_total`; otherwise add `10` to `sink_total`. Print `lift_total`, then `sink_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
220
40
4
```

```tests
assert leg == 12
assert lift_total == 220
assert sink_total == 40
assert steep_count == 4
```

```solution
leg = 0
lift_total = 0
sink_total = 0
steep_count = 0
while leg < 12:
    leg += 1
    if leg % 3 == 0:
        lift_total += 40
        steep_count += 1
    elif leg % 2 == 0:
        lift_total += 15
    else:
        sink_total += 10
print(lift_total)
print(sink_total)
print(steep_count)
```
