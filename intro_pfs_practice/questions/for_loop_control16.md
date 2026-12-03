---
id: intro_pfs_practice.for_loop_control16
type: code
title: Combining continue and break for survey counts
teaches: for_loop_control
requires: for_loops_basic
---
A ecologist totals survey counts (in count) from `7` trials run in order: `6`, `8`, `8`, `5`, `3`, `7`, `7`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[6, 8, 8, 5, 3, 7, 7]`, `break` out of the loop as soon as `total` reaches `22` or more, after adding each value to `total`. Print `total`.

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
for volume in [6, 8, 8, 5, 3, 7, 7]:
    total += volume
    if total >= 22:
        break
print(total)
```
