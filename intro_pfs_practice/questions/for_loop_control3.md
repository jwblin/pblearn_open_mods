---
id: intro_pfs_practice.for_loop_control3
type: code
title: Skipping an aborted trial with continue (surveyor)
teaches: for_loop_control
requires: for_loops_basic
---
A surveyor totals elevation marks (in m) from `8` trials run in order: `2`, `7`, `3`, `6`, `1`, `0`, `4`, `8` -- trial `6`'s volume of `0` m means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[2, 7, 3, 6, 1, 0, 4, 8]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
31
```

```tests
assert total == 31
```

```solution
total = 0
for volume in [2, 7, 3, 6, 1, 0, 4, 8]:
    if volume == 0:
        continue
    total += volume
print(total)
```
