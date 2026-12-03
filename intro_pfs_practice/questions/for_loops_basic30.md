---
id: intro_pfs_practice.for_loops_basic30
type: code
title: Counting high readings at a pumping station with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A pumping station records `4` flow readings: `112`, `118`, `97`, `86`. A reading is flagged whenever it is above `90`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[112, 118, 97, 86]`, add `1` to `flagged` whenever the reading is above `90`. Print `flagged`.

```starter
# your code here
```

```expected
3
```

```tests
assert flagged == 3
```

```solution
flagged = 0
for reading in [112, 118, 97, 86]:
    if reading > 90:
        flagged += 1
print(flagged)
```
