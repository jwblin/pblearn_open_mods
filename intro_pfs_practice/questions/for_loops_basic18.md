---
id: intro_pfs_practice.for_loops_basic18
type: code
title: Counting low readings at a substation with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A substation records `6` load readings: `85`, `95`, `112`, `110`, `115`, `119`. A reading is flagged whenever it is below `90`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[85, 95, 112, 110, 115, 119]`, add `1` to `flagged` whenever the reading is below `90`. Print `flagged`.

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
for reading in [85, 95, 112, 110, 115, 119]:
    if reading < 90:
        flagged += 1
print(flagged)
```
