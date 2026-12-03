---
id: intro_pfs_practice.for_loop_control4
type: code
title: Combining continue and break for sensor logs
teaches: for_loop_control
requires: for_loops_basic
---
A analyst totals sensor logs (in units) from `7` trials run in order: `7`, `9`, `6`, `5`, `6`, `3`, `5`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[7, 9, 6, 5, 6, 3, 5]`, `break` out of the loop as soon as `total` reaches `22` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
22
```

```tests
assert total == 22
```

```solution
total = 0
for volume in [7, 9, 6, 5, 6, 3, 5]:
    total += volume
    if total >= 22:
        break
print(total)
```
