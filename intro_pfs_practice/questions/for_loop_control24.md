---
id: intro_pfs_practice.for_loop_control24
type: code
title: Combining continue and break for case counts
teaches: for_loop_control
requires: for_loops_basic
---
A epidemiologist totals case counts (in cases) from `9` trials run in order: `6`, `6`, `3`, `2`, `3`, `2`, `7`, `9`, `5`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[6, 6, 3, 2, 3, 2, 7, 9, 5]`, `break` out of the loop as soon as `total` reaches `17` or more, after adding each value to `total`. Print `total`.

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
for volume in [6, 6, 3, 2, 3, 2, 7, 9, 5]:
    total += volume
    if total >= 17:
        break
print(total)
```
