---
id: intro_pfs_practice.for_loop_control8
type: code
title: Combining continue and break for test measurements
teaches: for_loop_control
requires: for_loops_basic
---
A engineer totals test measurements (in N) from `8` trials run in order: `6`, `2`, `6`, `9`, `7`, `9`, `7`, `2`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[6, 2, 6, 9, 7, 9, 7, 2]`, `break` out of the loop as soon as `total` reaches `23` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
23
```

```tests
assert total == 23
```

```solution
total = 0
for volume in [6, 2, 6, 9, 7, 9, 7, 2]:
    total += volume
    if total >= 23:
        break
print(total)
```
