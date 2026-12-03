---
id: intro_pfs_practice.general_nested_loops19
type: code
title: Simulating a kiln firing cycle with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A kiln firing cycle starts at a temperature of `70` degrees. Each time the temperature is below `90`, the simulation rebuilds `moisture_level` from `0`, adding `20` on each step as long as it stays below `50`, before raising `temperature` by `10` and repeating. Assign `temperature` the value `70` and `total_increments` the value `0`. Using a `while` loop that runs as long as `temperature` is below `90`, with a nested `while` loop that rebuilds `moisture_level` from `0` in steps of `20` as long as it stays below `50` (counting every step in `total_increments`), then raises `temperature` by `10` after the inner loop finishes, print `temperature` followed by `total_increments`, separated by a space.

```starter
# your code here
```

```expected
90 6
```

```tests
assert temperature == 90
assert total_increments == 6
```

```solution
temperature = 70
total_increments = 0
while temperature < 90:
    moisture_level = 0
    while moisture_level < 50:
        moisture_level += 20
        total_increments += 1
    temperature += 10
print(temperature, total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
