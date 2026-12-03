---
id: intro_pfs_practice.general_nested_loops9
type: code
title: Simulating a kiln firing cycle with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A kiln firing cycle runs `4` outer cycles. On each outer cycle, `moisture_level` rebuilds from `0` in steps of `15` as long as it stays below `40`. Assign `total_increments` the value `0`. Using a `for` loop over `range(4)`, with a nested `while` loop that rebuilds `moisture_level` from `0` in steps of `15` as long as it stays below `40` (counting every step in `total_increments`), print `total_increments`.

```starter
# your code here
```

```expected
12
```

```tests
assert total_increments == 12
```

```solution
total_increments = 0
for _ in range(4):
    moisture_level = 0
    while moisture_level < 40:
        moisture_level += 15
        total_increments += 1
print(total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
