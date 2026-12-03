---
id: intro_pfs_practice.for_loops_basic16
type: code
title: Counting low readings at a fishery with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A fishery records `6` salinity readings: `83`, `117`, `111`, `103`, `120`, `107`. A reading is flagged whenever it is below `90`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[83, 117, 111, 103, 120, 107]`, add `1` to `flagged` whenever the reading is below `90`. Print `flagged`.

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
for reading in [83, 117, 111, 103, 120, 107]:
    if reading < 90:
        flagged += 1
print(flagged)
```
