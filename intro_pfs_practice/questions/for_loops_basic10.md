---
id: intro_pfs_practice.for_loops_basic10
type: code
title: Counting low readings at a observatory with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A observatory records `6` wind readings: `105`, `109`, `115`, `114`, `115`, `116`. A reading is flagged whenever it is below `105`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[105, 109, 115, 114, 115, 116]`, add `1` to `flagged` whenever the reading is below `105`. Print `flagged`.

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
for reading in [105, 109, 115, 114, 115, 116]:
    if reading < 105:
        flagged += 1
print(flagged)
```
