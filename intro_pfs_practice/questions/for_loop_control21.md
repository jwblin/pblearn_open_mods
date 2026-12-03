---
id: intro_pfs_practice.for_loop_control21
type: code
title: Skipping an aborted trial with continue (roboticist)
teaches: for_loop_control
requires: for_loops_basic
---
A roboticist totals sensor pings (in ms) from `7` trials run in order: `2`, `7`, `8`, `6`, `0`, `7`, `9` -- trial `5`'s volume of `0` ms means the trial was aborted and must be left out of the total. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[2, 7, 8, 6, 0, 7, 9]`, use `continue` to skip adding any volume of `0` to `total`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
39
```

```tests
assert total == 39
```

```solution
total = 0
for volume in [2, 7, 8, 6, 0, 7, 9]:
    if volume == 0:
        continue
    total += volume
print(total)
```
