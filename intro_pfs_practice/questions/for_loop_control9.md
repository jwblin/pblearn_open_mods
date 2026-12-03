---
id: intro_pfs_practice.for_loop_control9
type: code
title: Skipping an aborted trial with continue (pilot)
teaches: for_loop_control
requires: for_loops_basic
---
A pilot totals fuel readings (in L) from `8` trials run in order: `9`, `0`, `5`, `6`, `2`, `6`, `1`, `6` -- trial `2`'s volume of `0` L means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[9, 0, 5, 6, 2, 6, 1, 6]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
35
```

```tests
assert total == 35
```

```solution
total = 0
for volume in [9, 0, 5, 6, 2, 6, 1, 6]:
    if volume == 0:
        continue
    total += volume
print(total)
```
