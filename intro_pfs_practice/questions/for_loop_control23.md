---
id: intro_pfs_practice.for_loop_control23
type: code
title: Skipping an aborted trial with continue (toxicologist)
teaches: for_loop_control
requires: for_loops_basic
---
A toxicologist totals assay results (in ppb) from `7` trials run in order: `5`, `4`, `7`, `0`, `2`, `8`, `2` -- trial `4`'s volume of `0` ppb means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[5, 4, 7, 0, 2, 8, 2]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
28
```

```tests
assert total == 28
```

```solution
total = 0
for volume in [5, 4, 7, 0, 2, 8, 2]:
    if volume == 0:
        continue
    total += volume
print(total)
```
