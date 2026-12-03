---
id: intro_pfs_practice.general_nested_loops18
type: code
title: Simulating a fermentation process with nested loops
teaches: general_nested_loops
requires: for_loops_basic, while_loops_basic
---
A fermentation process runs `5` outer cycles. On each outer cycle, `alcohol_level` rebuilds from `0` in steps of `20` as long as it stays below `50`. Assign `total_increments` the value `0`. Using a `for` loop over `range(5)`, with a nested `while` loop that rebuilds `alcohol_level` from `0` in steps of `20` as long as it stays below `50` (counting every step in `total_increments`), print `total_increments`.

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
for _ in range(5):
    alcohol_level = 0
    while alcohol_level < 50:
        alcohol_level += 20
        total_increments += 1
print(total_increments)
```

```learn_more
For more information on general nested looping, see Sections
7.2.5 and 8.2.6 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
