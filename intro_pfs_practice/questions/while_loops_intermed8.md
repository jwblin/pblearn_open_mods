---
id: intro_pfs_practice.while_loops_intermed8
type: code
title: Splitting legs into lift and sink totals for a glider
teaches: while_loops_intermed
requires: while_loops_basic
---
The glider's variometer is checked at `8` legs. Every leg that's a multiple of `3` is a steep lift of `45` m; every other even-numbered leg is a gentle lift of `15` m; every odd-numbered leg that isn't a multiple of `3` is a sink of `10` m. Assign `leg` the value `0`, `lift_total` the value `0`, `sink_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `leg` is below `8`: add `1` to `leg`; if `leg` is evenly divisible by `3`, add `45` to `lift_total` and add `1` to `steep_count`; otherwise, if `leg` is evenly divisible by `2`, add `15` to `lift_total`; otherwise add `10` to `sink_total`. Print `lift_total`, then `sink_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
135
30
2
```

```tests
assert leg == 8
assert lift_total == 135
assert sink_total == 30
assert steep_count == 2
```

```solution
leg = 0
lift_total = 0
sink_total = 0
steep_count = 0
while leg < 8:
    leg += 1
    if leg % 3 == 0:
        lift_total += 45
        steep_count += 1
    elif leg % 2 == 0:
        lift_total += 15
    else:
        sink_total += 10
print(lift_total)
print(sink_total)
print(steep_count)
```
