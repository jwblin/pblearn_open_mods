---
id: intro_pfs_practice.for_loops_basic12
type: code
title: Counting low readings at a dairy farm with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A dairy farm records `6` milk yield readings: `118`, `99`, `81`, `96`, `112`, `93`. A reading is flagged whenever it is below `90`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[118, 99, 81, 96, 112, 93]`, add `1` to `flagged` whenever the reading is below `90`. Print `flagged`.

```starter
# your code here
```

```expected
1
```

```tests
assert flagged == 1
```

```solution
flagged = 0
for reading in [118, 99, 81, 96, 112, 93]:
    if reading < 90:
        flagged += 1
print(flagged)
```
