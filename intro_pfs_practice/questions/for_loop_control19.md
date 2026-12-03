---
id: intro_pfs_practice.for_loop_control19
type: code
title: Skipping an aborted trial with continue (oceanographer)
teaches: for_loop_control
requires: for_loops_basic
---
A oceanographer totals buoy readings (in m) from `8` trials run in order: `4`, `9`, `7`, `4`, `2`, `7`, `0`, `5` -- trial `7`'s volume of `0` m means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[4, 9, 7, 4, 2, 7, 0, 5]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
38
```

```tests
assert total == 38
```

```solution
total = 0
for volume in [4, 9, 7, 4, 2, 7, 0, 5]:
    if volume == 0:
        continue
    total += volume
print(total)
```
