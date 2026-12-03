---
id: intro_pfs_practice.for_loop_control5
type: code
title: Skipping an aborted trial with continue (inspector)
teaches: for_loop_control
requires: for_loops_basic
---
A inspector totals batch samples (in g) from `7` trials run in order: `6`, `0`, `2`, `5`, `2`, `7`, `5` -- trial `2`'s volume of `0` g means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[6, 0, 2, 5, 2, 7, 5]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
27
```

```tests
assert total == 27
```

```solution
total = 0
for volume in [6, 0, 2, 5, 2, 7, 5]:
    if volume == 0:
        continue
    total += volume
print(total)
```
