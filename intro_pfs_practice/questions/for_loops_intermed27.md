---
id: intro_pfs_practice.for_loops_intermed27
type: code
title: Splitting waypoints into dive and surface totals with a for loop
teaches: for_loops_intermed
requires: for_loops_basic
---
A submarine pilot logging depth checks their instrument at `8` waypoints. Every waypoint that's a multiple of `3` is a steep dive of `45` m; every other even-numbered waypoint is a gentle dive of `10` m; every odd-numbered waypoint that isn't a multiple of `3` is a surface of `10` m. Assign `dive_total` the value `0`, `surface_total` the value `0`, and `steep_count` the value `0`. Using a `for` loop over `range(1, 9)`: if the waypoint number is evenly divisible by `3`, add `45` to `dive_total` and add `1` to `steep_count`; otherwise, if it is evenly divisible by `2`, add `10` to `dive_total`; otherwise add `10` to `surface_total`. Print `dive_total`, then `surface_total`, then `steep_count`, one per line.

```starter
# your code here
```

```expected
120
30
2
```

```tests
assert dive_total == 120
assert surface_total == 30
assert steep_count == 2
```

```solution
dive_total = 0
surface_total = 0
steep_count = 0
for waypoint in range(1, 9):
    if waypoint % 3 == 0:
        dive_total += 45
        steep_count += 1
    elif waypoint % 2 == 0:
        dive_total += 10
    else:
        surface_total += 10
print(dive_total)
print(surface_total)
print(steep_count)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
