---
id: intro_pfs_practice.for_loops_basic22
type: code
title: Counting high readings at a nursery with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A nursery records `6` humidity readings: `110`, `80`, `81`, `86`, `87`, `109`. A reading is flagged whenever it is above `95`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[110, 80, 81, 86, 87, 109]`, add `1` to `flagged` whenever the reading is above `95`. Print `flagged`.

```starter
# your code here
```

```expected
2
```

```tests
assert flagged == 2
```

```solution
flagged = 0
for reading in [110, 80, 81, 86, 87, 109]:
    if reading > 95:
        flagged += 1
print(flagged)
```
