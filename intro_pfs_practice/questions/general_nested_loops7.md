---
id: intro_pfs_practice.general_nested_loops7
type: code
title: Simulating a water treatment cycle with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A water treatment cycle starts at a chlorine level of `65` degrees. Each time the chlorine level is below `90`, the simulation rebuilds `turbidity` from `0`, adding `10` on each step as long as it stays below `60`, before raising `chlorine_level` by `10` and repeating. Assign `chlorine_level` the value `65` and `total_increments` the value `0`. Using a `while` loop that runs as long as `chlorine_level` is below `90`, with a nested `while` loop that rebuilds `turbidity` from `0` in steps of `10` as long as it stays below `60` (counting every step in `total_increments`), then raises `chlorine_level` by `10` after the inner loop finishes, print `chlorine_level` followed by `total_increments`, separated by a space.

```starter
# your code here
```

```expected
95 18
```

```tests
assert chlorine_level == 95
assert total_increments == 18
```

```solution
chlorine_level = 65
total_increments = 0
while chlorine_level < 90:
    turbidity = 0
    while turbidity < 60:
        turbidity += 10
        total_increments += 1
    chlorine_level += 10
print(chlorine_level, total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
