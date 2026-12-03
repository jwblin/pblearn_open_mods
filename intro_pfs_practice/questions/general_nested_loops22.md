---
id: intro_pfs_practice.general_nested_loops22
type: code
title: Simulating a furnace cycle with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A furnace cycle starts at a heat level of `75` degrees. Each time the heat level is below `90`, the simulation rebuilds `pressure` from `0`, adding `20` on each step as long as it stays below `50`, before raising `heat_level` by `10` and repeating. Assign `heat_level` the value `75` and `total_increments` the value `0`. Using a `while` loop that runs as long as `heat_level` is below `90`, with a nested `while` loop that rebuilds `pressure` from `0` in steps of `20` as long as it stays below `50` (counting every step in `total_increments`), then raises `heat_level` by `10` after the inner loop finishes, print `heat_level` followed by `total_increments`, separated by a space.

```starter
# your code here
```

```expected
95 6
```

```tests
assert heat_level == 95
assert total_increments == 6
```

```solution
heat_level = 75
total_increments = 0
while heat_level < 90:
    pressure = 0
    while pressure < 50:
        pressure += 20
        total_increments += 1
    heat_level += 10
print(heat_level, total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
