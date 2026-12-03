---
id: intro_pfs_practice.for_loops_intermed4
type: code
title: Splitting waypoints into climb and drop totals with a for loop
teaches: for_loops_intermed
requires: for_loops_basic
---
A drone on a survey checks their instrument at `12` waypoints. Every waypoint that's a multiple of `3` is a steep climb of `30` m; every other even-numbered waypoint is a gentle climb of `10` m; every odd-numbered waypoint that isn't a multiple of `3` is a drop of `10` m. Assign `climb_total` the value `0`, `drop_total` the value `0`, and `steep_count` the value `0`. Using a `for` loop over `range(1, 13)`: if the waypoint number is evenly divisible by `3`, add `30` to `climb_total` and add `1` to `steep_count`; otherwise, if it is evenly divisible by `2`, add `10` to `climb_total`; otherwise add `10` to `drop_total`. Print `climb_total`, then `drop_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
160
40
4
```

```tests
assert climb_total == 160
assert drop_total == 40
assert steep_count == 4
```

```solution
climb_total = 0
drop_total = 0
steep_count = 0
for waypoint in range(1, 13):
    if waypoint % 3 == 0:
        climb_total += 30
        steep_count += 1
    elif waypoint % 2 == 0:
        climb_total += 10
    else:
        drop_total += 10
print(climb_total)
print(drop_total)
print(steep_count)
```
