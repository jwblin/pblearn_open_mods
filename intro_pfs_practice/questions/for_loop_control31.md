---
id: intro_pfs_practice.for_loop_control31
type: code
title: Skipping an aborted trial with continue (viticulturist)
teaches: for_loop_control
requires: for_loops_basic
---
A viticulturist totals brix readings (in Brix) from `8` trials run in order: `4`, `1`, `4`, `0`, `9`, `4`, `7`, `3` -- trial `4`'s volume of `0` Brix means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[4, 1, 4, 0, 9, 4, 7, 3]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
32
```

```tests
assert total == 32
```

```solution
total = 0
for volume in [4, 1, 4, 0, 9, 4, 7, 3]:
    if volume == 0:
        continue
    total += volume
print(total)
```
