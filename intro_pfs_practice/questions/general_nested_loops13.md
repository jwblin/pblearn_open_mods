---
id: intro_pfs_practice.general_nested_loops13
type: code
title: Simulating a reactor startup with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A reactor startup starts at a temperature of `70` degrees. Each time the temperature is below `110`, the simulation rebuilds `coolant_level` from `0`, adding `15` on each step as long as it stays below `60`, before raising `temperature` by `10` and repeating. Assign `temperature` the value `70` and `total_increments` the value `0`. Using a `while` loop that runs as long as `temperature` is below `110`, with a nested `while` loop that rebuilds `coolant_level` from `0` in steps of `15` as long as it stays below `60` (counting every step in `total_increments`), then raises `temperature` by `10` after the inner loop finishes, print `temperature` followed by `total_increments`, separated by a space.

```starter
# your code here
```

```expected
110 16
```

```tests
assert temperature == 110
assert total_increments == 16
```

```solution
temperature = 70
total_increments = 0
while temperature < 110:
    coolant_level = 0
    while coolant_level < 60:
        coolant_level += 15
        total_increments += 1
    temperature += 10
print(temperature, total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
