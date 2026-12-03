---
id: intro_pfs_practice.for_loop_control36
type: code
title: Combining continue and break for survey counts
teaches: for_loop_control
requires: for_loops_basic
---
A herpetologist totals survey counts (in count) from `9` trials run in order: `7`, `9`, `3`, `4`, `2`, `9`, `4`, `9`, `2`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[7, 9, 3, 4, 2, 9, 4, 9, 2]`, `break` out of the loop as soon as `total` reaches `23` or more, after adding each value to `total`. Print `total`.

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
for volume in [7, 9, 3, 4, 2, 9, 4, 9, 2]:
    total += volume
    if total >= 23:
        break
print(total)
```
