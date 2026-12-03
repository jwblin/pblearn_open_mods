---
id: intro_pfs_practice.for_loops_basic14
type: code
title: Counting low readings at a foundry with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A foundry records `5` temperature readings: `117`, `115`, `110`, `103`, `100`. A reading is flagged whenever it is below `90`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[117, 115, 110, 103, 100]`, add `1` to `flagged` whenever the reading is below `90`. Print `flagged`.

```starter
# your code here
```

```expected
0
```

```tests
assert flagged == 0
```

```solution
flagged = 0
for reading in [117, 115, 110, 103, 100]:
    if reading < 90:
        flagged += 1
print(flagged)
```
