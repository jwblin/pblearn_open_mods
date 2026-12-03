---
id: intro_pfs_practice.for_loop_control20
type: code
title: Combining continue and break for station readings
teaches: for_loop_control
requires: for_loops_basic
---
A climatologist totals station readings (in mm) from `8` trials run in order: `5`, `5`, `4`, `7`, `4`, `6`, `4`, `7`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[5, 5, 4, 7, 4, 6, 4, 7]`, `break` out of the loop as soon as `total` reaches `21` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
21
```

```tests
assert total == 21
```

```solution
total = 0
for volume in [5, 5, 4, 7, 4, 6, 4, 7]:
    total += volume
    if total >= 21:
        break
print(total)
```
