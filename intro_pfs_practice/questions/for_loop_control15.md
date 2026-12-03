---
id: intro_pfs_practice.for_loop_control15
type: code
title: Skipping an aborted trial with continue (agronomist)
teaches: for_loop_control
requires: for_loops_basic
---
A agronomist totals soil readings (in ppm) from `8` trials run in order: `4`, `2`, `1`, `2`, `10`, `0`, `2`, `9` -- trial `6`'s volume of `0` ppm means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[4, 2, 1, 2, 10, 0, 2, 9]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
30
```

```tests
assert total == 30
```

```solution
total = 0
for volume in [4, 2, 1, 2, 10, 0, 2, 9]:
    if volume == 0:
        continue
    total += volume
print(total)
```
