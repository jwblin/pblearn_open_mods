---
id: intro_pfs_practice.for_loop_control2
type: code
title: Combining continue and break for gauge readings
teaches: for_loop_control
requires: for_loops_basic
---
A technician totals gauge readings (in psi) from `9` trials run in order: `4`, `9`, `4`, `3`, `7`, `4`, `8`, `9`, `2`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[4, 9, 4, 3, 7, 4, 8, 9, 2]`, `break` out of the loop as soon as `total` reaches `20` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
20
```

```tests
assert total == 20
```

```solution
total = 0
for volume in [4, 9, 4, 3, 7, 4, 8, 9, 2]:
    total += volume
    if total >= 20:
        break
print(total)
```
