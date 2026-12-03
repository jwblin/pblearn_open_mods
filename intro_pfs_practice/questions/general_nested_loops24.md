---
id: intro_pfs_practice.general_nested_loops24
type: code
title: Simulating a battery charge cycle with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A battery charge cycle runs `3` outer cycles. On each outer cycle, `voltage` rebuilds from `0` in steps of `20` as long as it stays below `40`. Assign `total_increments` the value `0`. Using a `for` loop over `range(3)`, with a nested `while` loop that rebuilds `voltage` from `0` in steps of `20` as long as it stays below `40` (counting every step in `total_increments`), print `total_increments`.

```starter
# your code here
```

```expected
6
```

```tests
assert total_increments == 6
```

```solution
total_increments = 0
for _ in range(3):
    voltage = 0
    while voltage < 40:
        voltage += 20
        total_increments += 1
print(total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
