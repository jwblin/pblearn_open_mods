---
id: intro_pfs_practice.for_loop_control33
type: code
title: Skipping an aborted trial with continue (mycologist)
teaches: for_loop_control
requires: for_loops_basic
---
A mycologist totals spore counts (in spores) from `6` trials run in order: `9`, `7`, `7`, `0`, `6`, `1` -- trial `4`'s volume of `0` spores means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[9, 7, 7, 0, 6, 1]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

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
for volume in [9, 7, 7, 0, 6, 1]:
    if volume == 0:
        continue
    total += volume
print(total)
```
