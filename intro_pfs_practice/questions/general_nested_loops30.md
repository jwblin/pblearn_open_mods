---
id: intro_pfs_practice.general_nested_loops30
type: code
title: Simulating a distillation process with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A distillation process runs `4` outer cycles. On each outer cycle, `purity_level` rebuilds from `0` in steps of `10` as long as it stays below `60`. Assign `total_increments` the value `0`. Using a `for` loop over `range(4)`, with a nested `while` loop that rebuilds `purity_level` from `0` in steps of `10` as long as it stays below `60` (counting every step in `total_increments`), print `total_increments`.

```starter
# your code here
```

```expected
24
```

```tests
assert total_increments == 24
```

```solution
total_increments = 0
for _ in range(4):
    purity_level = 0
    while purity_level < 60:
        purity_level += 10
        total_increments += 1
print(total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
