---
id: intro_pfs_practice.for_loop_control17
type: code
title: Skipping an aborted trial with continue (acoustician)
teaches: for_loop_control
requires: for_loops_basic
---
A acoustician totals noise readings (in dB) from `7` trials run in order: `5`, `5`, `1`, `0`, `7`, `8`, `9` -- trial `4`'s volume of `0` dB means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[5, 5, 1, 0, 7, 8, 9]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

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
for volume in [5, 5, 1, 0, 7, 8, 9]:
    if volume == 0:
        continue
    total += volume
print(total)
```
