---
id: intro_pfs_practice.for_loops_basic28
type: code
title: Counting low readings at a test cell with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A test cell records `5` thrust readings: `106`, `119`, `95`, `98`, `91`. A reading is flagged whenever it is below `90`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[106, 119, 95, 98, 91]`, add `1` to `flagged` whenever the reading is below `90`. Print `flagged`.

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
for reading in [106, 119, 95, 98, 91]:
    if reading < 90:
        flagged += 1
print(flagged)
```
