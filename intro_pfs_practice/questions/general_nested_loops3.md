---
id: intro_pfs_practice.general_nested_loops3
type: code
title: Simulating a reactor startup with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A reactor startup runs `5` outer cycles. On each outer cycle, `coolant_level` rebuilds from `0` in steps of `20` as long as it stays below `40`. Assign `total_increments` the value `0`. Using a `for` loop over `range(5)`, with a nested `while` loop that rebuilds `coolant_level` from `0` in steps of `20` as long as it stays below `40` (counting every step in `total_increments`), print `total_increments`.

```starter
# your code here
```

```expected
10
```

```tests
assert total_increments == 10
```

```solution
total_increments = 0
for _ in range(5):
    coolant_level = 0
    while coolant_level < 40:
        coolant_level += 20
        total_increments += 1
print(total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
