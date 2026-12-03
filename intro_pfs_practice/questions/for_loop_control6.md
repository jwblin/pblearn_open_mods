---
id: intro_pfs_practice.for_loop_control6
type: code
title: Combining continue and break for flow readings
teaches: for_loop_control
requires: for_loops_basic
---
A operator totals flow readings (in L/min) from `6` trials run in order: `7`, `9`, `8`, `2`, `8`, `3`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[7, 9, 8, 2, 8, 3]`, `break` out of the loop as soon as `total` reaches `24` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
24
```

```tests
assert total == 24
```

```solution
total = 0
for volume in [7, 9, 8, 2, 8, 3]:
    total += volume
    if total >= 24:
        break
print(total)
```
