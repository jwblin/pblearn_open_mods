---
id: intro_pfs_practice.for_loop_control22
type: code
title: Combining continue and break for stress readings
teaches: for_loop_control
requires: for_loops_basic
---
A materials scientist totals stress readings (in MPa) from `9` trials run in order: `3`, `2`, `5`, `9`, `2`, `4`, `4`, `8`, `7`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[3, 2, 5, 9, 2, 4, 4, 8, 7]`, `break` out of the loop as soon as `total` reaches `19` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
19
```

```tests
assert total == 19
```

```solution
total = 0
for volume in [3, 2, 5, 9, 2, 4, 4, 8, 7]:
    total += volume
    if total >= 19:
        break
print(total)
```
