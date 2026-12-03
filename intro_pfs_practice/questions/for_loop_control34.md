---
id: intro_pfs_practice.for_loop_control34
type: code
title: Combining continue and break for trap counts
teaches: for_loop_control
requires: for_loops_basic
---
A entomologist totals trap counts (in insects) from `6` trials run in order: `4`, `2`, `4`, `8`, `6`, `2`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[4, 2, 4, 8, 6, 2]`, `break` out of the loop as soon as `total` reaches `10` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
10
```

```tests
assert total == 10
```

```solution
total = 0
for volume in [4, 2, 4, 8, 6, 2]:
    total += volume
    if total >= 10:
        break
print(total)
```
