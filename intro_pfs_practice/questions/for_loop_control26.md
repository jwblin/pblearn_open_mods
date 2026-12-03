---
id: intro_pfs_practice.for_loop_control26
type: code
title: Combining continue and break for gas readings
teaches: for_loop_control
requires: for_loops_basic
---
A volcanologist totals gas readings (in ppm) from `8` trials run in order: `4`, `7`, `8`, `4`, `5`, `6`, `7`, `8`. Assign `total` the value `0`. Using a `for` loop that iterates directly over the list `[4, 7, 8, 4, 5, 6, 7, 8]`, `break` out of the loop as soon as `total` reaches `23` or more, after adding each value to `total`. Print `total`.

```starter
# your code here
```

```expected
23
```

```tests
assert total == 23
```

```solution
total = 0
for volume in [4, 7, 8, 4, 5, 6, 7, 8]:
    total += volume
    if total >= 23:
        break
print(total)
```
