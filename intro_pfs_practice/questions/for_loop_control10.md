---
id: intro_pfs_practice.for_loop_control10
type: code
title: Combining continue and break for core samples
teaches: for_loop_control
requires: for_loops_basic
---
A geologist totals core samples (in cm) from `6` trials run in order: `8`, `2`, `4`, `4`, `4`, `3`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[8, 2, 4, 4, 4, 3]`, `break` out of the loop as soon as `total` reaches `14` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
14
```

```tests
assert total == 14
```

```solution
total = 0
for volume in [8, 2, 4, 4, 4, 3]:
    total += volume
    if total >= 14:
        break
print(total)
```
