---
id: intro_pfs_practice.general_nested_loops36
type: code
title: Simulating a annealing process with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A annealing process runs `3` outer cycles. On each outer cycle, `stress_level` rebuilds from `0` in steps of `10` as long as it stays below `50`. Assign `total_increments` the value `0`. Using a `for` loop over `range(3)`, with a nested `while` loop that rebuilds `stress_level` from `0` in steps of `10` as long as it stays below `50` (counting every step in `total_increments`), print `total_increments`.

```starter
# your code here
```

```expected
15
```

```tests
assert total_increments == 15
```

```solution
total_increments = 0
for _ in range(3):
    stress_level = 0
    while stress_level < 50:
        stress_level += 10
        total_increments += 1
print(total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
