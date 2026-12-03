---
id: intro_pfs_practice.for_loop_control11
type: code
title: Skipping an aborted trial with continue (biologist)
teaches: for_loop_control
requires: for_loops_basic
---
A biologist totals culture counts (in cells) from `8` trials run in order: `7`, `2`, `0`, `2`, `5`, `7`, `10`, `10` -- trial `3`'s volume of `0` cells means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[7, 2, 0, 2, 5, 7, 10, 10]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
43
```

```tests
assert total == 43
```

```solution
total = 0
for volume in [7, 2, 0, 2, 5, 7, 10, 10]:
    if volume == 0:
        continue
    total += volume
print(total)
```
