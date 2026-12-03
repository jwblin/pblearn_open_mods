---
id: intro_pfs_practice.for_loop_control25
type: code
title: Skipping an aborted trial with continue (astronomer)
teaches: for_loop_control
requires: for_loops_basic
---
A astronomer totals exposure readings (in s) from `8` trials run in order: `1`, `5`, `1`, `10`, `9`, `10`, `0`, `6` -- trial `7`'s volume of `0` s means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[1, 5, 1, 10, 9, 10, 0, 6]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
42
```

```tests
assert total == 42
```

```solution
total = 0
for volume in [1, 5, 1, 10, 9, 10, 0, 6]:
    if volume == 0:
        continue
    total += volume
print(total)
```
