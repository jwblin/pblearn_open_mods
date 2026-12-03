---
id: intro_pfs_practice.while_loops_intermed14
type: code
title: Splitting waypoints into climb and drop totals for a drone
teaches: while_loops_intermed
requires: while_loops_basic
---
The drone's altimeter is checked at `12` waypoints. Every waypoint that's a multiple of `3` is a steep climb of `40` m; every other even-numbered waypoint is a gentle climb of `12` m; every odd-numbered waypoint that isn't a multiple of `3` is a drop of `10` m. Assign `waypoint` the value `0`, `climb_total` the value `0`, `drop_total` the value `0`, and `steep_count` the value `0`. Using a `while` loop that continues while `waypoint` is below `12`: add `1` to `waypoint`; if `waypoint` is evenly divisible by `3`, add `40` to `climb_total` and add `1` to `steep_count`; otherwise, if `waypoint` is evenly divisible by `2`, add `12` to `climb_total`; otherwise add `10` to `drop_total`. Print `climb_total`, then `drop_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
208
40
4
```

```tests
assert waypoint == 12
assert climb_total == 208
assert drop_total == 40
assert steep_count == 4
```

```solution
waypoint = 0
climb_total = 0
drop_total = 0
steep_count = 0
while waypoint < 12:
    waypoint += 1
    if waypoint % 3 == 0:
        climb_total += 40
        steep_count += 1
    elif waypoint % 2 == 0:
        climb_total += 12
    else:
        drop_total += 10
print(climb_total)
print(drop_total)
print(steep_count)
```
