---
id: intro_pfs_practice.for_loop_control29
type: code
title: Skipping an aborted trial with continue (pomologist)
teaches: for_loop_control
requires: for_loops_basic
---
A pomologist totals orchard counts (in fruit) from `7` trials run in order: `1`, `9`, `6`, `10`, `0`, `2`, `10` -- trial `5`'s volume of `0` fruit means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[1, 9, 6, 10, 0, 2, 10]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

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
for volume in [1, 9, 6, 10, 0, 2, 10]:
    if volume == 0:
        continue
    total += volume
print(total)
```
