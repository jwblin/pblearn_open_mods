---
id: intro_pfs_practice.for_loops_basic24
type: code
title: Counting high readings at a kiln with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A kiln records `5` temperature readings: `86`, `119`, `94`, `85`, `119`. A reading is flagged whenever it is above `105`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[86, 119, 94, 85, 119]`, add `1` to `flagged` whenever the reading is above `105`. Print `flagged`.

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
for reading in [86, 119, 94, 85, 119]:
    if reading > 105:
        flagged += 1
print(flagged)
```
