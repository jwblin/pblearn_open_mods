---
id: intro_pfs_practice.for_loop_control38
type: code
title: Combining continue and break for ring counts
teaches: for_loop_control
requires: for_loops_basic
---
A dendrologist totals ring counts (in rings) from `9` trials run in order: `5`, `7`, `2`, `8`, `9`, `5`, `4`, `5`, `6`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[5, 7, 2, 8, 9, 5, 4, 5, 6]`, `break` out of the loop as soon as `total` reaches `22` or more, after adding each value to `total`. Print `total`.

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
for volume in [5, 7, 2, 8, 9, 5, 4, 5, 6]:
    total += volume
    if total >= 22:
        break
print(total)
```
