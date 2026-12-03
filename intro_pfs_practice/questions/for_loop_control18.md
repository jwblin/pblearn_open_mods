---
id: intro_pfs_practice.for_loop_control18
type: code
title: Combining continue and break for tremor readings
teaches: for_loop_control
requires: for_loops_basic
---
A seismologist totals tremor readings (in mm) from `6` trials run in order: `5`, `5`, `5`, `8`, `6`, `7`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[5, 5, 5, 8, 6, 7]`, `break` out of the loop as soon as `total` reaches `15` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
15
```

```tests
assert total == 15
```

```solution
total = 0
for volume in [5, 5, 5, 8, 6, 7]:
    total += volume
    if total >= 15:
        break
print(total)
```
