---
id: intro_pfs_practice.while_loops_intermed7
type: code
title: Splitting waypoints into dive and surface totals for a submarine
teaches: while_loops_intermed
requires: while_loops_basic
---
The submarine's depth sensor is checked at `9` waypoints. Every waypoint that's a multiple of `3` is a steep dive of `35` m; every other even-numbered waypoint is a gentle dive of `15` m; every odd-numbered waypoint that isn't a multiple of `3` is a surface of `10` m. Assign `waypoint` the value `0`, `dive_total` the value `0`, `surface_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `waypoint` is below `9`: add `1` to `waypoint`; if `waypoint` is evenly divisible by `3`, add `35` to `dive_total` and add `1` to `steep_count`; otherwise, if `waypoint` is evenly divisible by `2`, add `15` to `dive_total`; otherwise add `10` to `surface_total`. Print `dive_total`, then `surface_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
150
30
3
```

```tests
assert waypoint == 9
assert dive_total == 150
assert surface_total == 30
assert steep_count == 3
```

```solution
waypoint = 0
dive_total = 0
surface_total = 0
steep_count = 0
while waypoint < 9:
    waypoint += 1
    if waypoint % 3 == 0:
        dive_total += 35
        steep_count += 1
    elif waypoint % 2 == 0:
        dive_total += 15
    else:
        surface_total += 10
print(dive_total)
print(surface_total)
print(steep_count)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
