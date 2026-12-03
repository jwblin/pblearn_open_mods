---
id: intro_pfs_practice.for_loops_basic2
type: code
title: Counting low readings at a greenhouse with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A greenhouse records `6` temperature readings: `101`, `98`, `118`, `105`, `92`, `92`. A reading is flagged whenever it is below `105`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[101, 98, 118, 105, 92, 92]`, add `1` to `flagged` whenever the reading is below `105`. Print `flagged`.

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
for reading in [101, 98, 118, 105, 92, 92]:
    if reading < 105:
        flagged += 1
print(flagged)
```
