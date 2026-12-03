---
id: intro_pfs_practice.for_loop_control30
type: code
title: Combining continue and break for hive counts
teaches: for_loop_control
requires: for_loops_basic
---
A apiarist totals hive counts (in bees) from `6` trials run in order: `6`, `5`, `6`, `9`, `9`, `7`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[6, 5, 6, 9, 9, 7]`, `break` out of the loop as soon as `total` reaches `17` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
17
```

```tests
assert total == 17
```

```solution
total = 0
for volume in [6, 5, 6, 9, 9, 7]:
    total += volume
    if total >= 17:
        break
print(total)
```
