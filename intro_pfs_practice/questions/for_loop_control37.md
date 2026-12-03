---
id: intro_pfs_practice.for_loop_control37
type: code
title: Skipping an aborted trial with continue (ichthyologist)
teaches: for_loop_control
requires: for_loops_basic
---
A ichthyologist totals catch counts (in fish) from `7` trials run in order: `7`, `10`, `6`, `10`, `10`, `0`, `9` -- trial `6`'s volume of `0` fish means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[7, 10, 6, 10, 10, 0, 9]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
52
```

```tests
assert total == 52
```

```solution
total = 0
for volume in [7, 10, 6, 10, 10, 0, 9]:
    if volume == 0:
        continue
    total += volume
print(total)
```
