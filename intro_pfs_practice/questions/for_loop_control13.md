---
id: intro_pfs_practice.for_loop_control13
type: code
title: Skipping an aborted trial with continue (hydrologist)
teaches: for_loop_control
requires: for_loops_basic
---
A hydrologist totals flow readings (in m3/s) from `6` trials run in order: `10`, `2`, `5`, `7`, `0`, `5` -- trial `5`'s volume of `0` m3/s means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[10, 2, 5, 7, 0, 5]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
29
```

```tests
assert total == 29
```

```solution
total = 0
for volume in [10, 2, 5, 7, 0, 5]:
    if volume == 0:
        continue
    total += volume
print(total)
```
