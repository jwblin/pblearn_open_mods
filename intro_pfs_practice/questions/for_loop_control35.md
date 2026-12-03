---
id: intro_pfs_practice.for_loop_control35
type: code
title: Skipping an aborted trial with continue (ornithologist)
teaches: for_loop_control
requires: for_loops_basic
---
A ornithologist totals nest counts (in nests) from `7` trials run in order: `5`, `2`, `10`, `3`, `0`, `2`, `8` -- trial `5`'s volume of `0` nests means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[5, 2, 10, 3, 0, 2, 8]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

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
for volume in [5, 2, 10, 3, 0, 2, 8]:
    if volume == 0:
        continue
    total += volume
print(total)
```
