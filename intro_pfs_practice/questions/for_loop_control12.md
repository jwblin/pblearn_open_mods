---
id: intro_pfs_practice.for_loop_control12
type: code
title: Combining continue and break for wind readings
teaches: for_loop_control
requires: for_loops_basic
---
A meteorologist totals wind readings (in km/h) from `6` trials run in order: `2`, `9`, `3`, `4`, `9`, `7`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[2, 9, 3, 4, 9, 7]`, `break` out of the loop as soon as `total` reaches `14` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
14
```

```tests
assert total == 14
```

```solution
total = 0
for volume in [2, 9, 3, 4, 9, 7]:
    total += volume
    if total >= 14:
        break
print(total)
```
