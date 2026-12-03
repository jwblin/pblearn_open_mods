---
id: intro_pfs_practice.for_loops_basic6
type: code
title: Counting low readings at a water plant with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A water plant records `6` turbidity readings: `96`, `87`, `84`, `81`, `115`, `110`. A reading is flagged whenever it is below `90`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[96, 87, 84, 81, 115, 110]`, add `1` to `flagged` whenever the reading is below `90`. Print `flagged`.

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
for reading in [96, 87, 84, 81, 115, 110]:
    if reading < 90:
        flagged += 1
print(flagged)
```
