---
id: intro_pfs_practice.for_loop_control14
type: code
title: Combining continue and break for alloy samples
teaches: for_loop_control
requires: for_loops_basic
---
A metallurgist totals alloy samples (in g) from `6` trials run in order: `7`, `4`, `8`, `4`, `5`, `4`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[7, 4, 8, 4, 5, 4]`, `break` out of the loop as soon as `total` reaches `19` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
19
```

```tests
assert total == 19
```

```solution
total = 0
for volume in [7, 4, 8, 4, 5, 4]:
    total += volume
    if total >= 19:
        break
print(total)
```
