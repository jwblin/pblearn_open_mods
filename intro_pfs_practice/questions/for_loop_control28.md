---
id: intro_pfs_practice.for_loop_control28
type: code
title: Combining continue and break for lake readings
teaches: for_loop_control
requires: for_loops_basic
---
A limnologist totals lake readings (in NTU) from `7` trials run in order: `4`, `2`, `6`, `7`, `5`, `5`, `7`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[4, 2, 6, 7, 5, 5, 7]`, `break` out of the loop as soon as `total` reaches `12` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
12
```

```tests
assert total == 12
```

```solution
total = 0
for volume in [4, 2, 6, 7, 5, 5, 7]:
    total += volume
    if total >= 12:
        break
print(total)
```
