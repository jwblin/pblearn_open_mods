---
id: intro_pfs_practice.for_loop_control32
type: code
title: Combining continue and break for soil depth readings
teaches: for_loop_control
requires: for_loops_basic
---
A pedologist totals soil depth readings (in cm) from `9` trials run in order: `5`, `3`, `9`, `4`, `2`, `2`, `7`, `9`, `2`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[5, 3, 9, 4, 2, 2, 7, 9, 2]`, `break` out of the loop as soon as `total` reaches `21` or more, after adding each value to `total`. Print `total`.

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
for volume in [5, 3, 9, 4, 2, 2, 7, 9, 2]:
    total += volume
    if total >= 21:
        break
print(total)
```
