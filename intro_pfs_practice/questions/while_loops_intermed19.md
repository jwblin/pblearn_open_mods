---
id: intro_pfs_practice.while_loops_intermed19
type: code
title: Splitting waypoints into climb and descend totals for a rover
teaches: while_loops_intermed
requires: while_loops_basic
---
The rover's altimeter is checked at `12` waypoints. Every waypoint that's a multiple of `3` is a steep climb of `45` m; every other even-numbered waypoint is a gentle climb of `15` m; every odd-numbered waypoint that isn't a multiple of `3` is a descend of `10` m. Assign `waypoint` the value `0`, `climb_total` the value `0`, `descend_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `waypoint` is below `12`: add `1` to `waypoint`; if `waypoint` is evenly divisible by `3`, add `45` to `climb_total` and add `1` to `steep_count`; otherwise, if `waypoint` is evenly divisible by `2`, add `15` to `climb_total`; otherwise add `10` to `descend_total`. Print `climb_total`, then `descend_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
240
40
4
```

```tests
assert waypoint == 12
assert climb_total == 240
assert descend_total == 40
assert steep_count == 4
```

```solution
waypoint = 0
climb_total = 0
descend_total = 0
steep_count = 0
while waypoint < 12:
    waypoint += 1
    if waypoint % 3 == 0:
        climb_total += 45
        steep_count += 1
    elif waypoint % 2 == 0:
        climb_total += 15
    else:
        descend_total += 10
print(climb_total)
print(descend_total)
print(steep_count)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
