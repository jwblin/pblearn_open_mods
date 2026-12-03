---
id: intro_pfs_practice.for_loops_basic4
type: code
title: Counting high readings at a solar farm with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A solar farm records `4` output readings: `93`, `116`, `120`, `120`. A reading is flagged whenever it is above `90`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[93, 116, 120, 120]`, add `1` to `flagged` whenever the reading is above `90`. Print `flagged`.

```starter
# your code here
```

```expected
4
```

```tests
assert flagged == 4
```

```solution
flagged = 0
for reading in [93, 116, 120, 120]:
    if reading > 90:
        flagged += 1
print(flagged)
```
