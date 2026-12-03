---
id: intro_pfs_practice.for_loop_control27
type: code
title: Skipping an aborted trial with continue (glaciologist)
teaches: for_loop_control
requires: for_loops_basic
---
A glaciologist totals ice-core readings (in cm) from `8` trials run in order: `3`, `10`, `9`, `1`, `4`, `0`, `6`, `4` -- trial `6`'s volume of `0` cm means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[3, 10, 9, 1, 4, 0, 6, 4]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
37
```

```tests
assert total == 37
```

```solution
total = 0
for volume in [3, 10, 9, 1, 4, 0, 6, 4]:
    if volume == 0:
        continue
    total += volume
print(total)
```
