---
id: intro_pfs_practice.for_loop_control7
type: code
title: Skipping an aborted trial with continue (researcher)
teaches: for_loop_control
requires: for_loops_basic
---
A researcher totals trial results (in mg) from `8` trials run in order: `10`, `0`, `6`, `8`, `6`, `6`, `4`, `3` -- trial `2`'s volume of `0` mg means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[10, 0, 6, 8, 6, 6, 4, 3]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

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
for volume in [10, 0, 6, 8, 6, 6, 4, 3]:
    if volume == 0:
        continue
    total += volume
print(total)
```
