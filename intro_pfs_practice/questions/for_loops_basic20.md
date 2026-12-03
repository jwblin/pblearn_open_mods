---
id: intro_pfs_practice.for_loops_basic20
type: code
title: Counting low readings at a pier with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A pier records `5` wave height readings: `110`, `91`, `115`, `101`, `114`. A reading is flagged whenever it is below `100`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[110, 91, 115, 101, 114]`, add `1` to `flagged` whenever the reading is below `100`. Print `flagged`.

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
for reading in [110, 91, 115, 101, 114]:
    if reading < 100:
        flagged += 1
print(flagged)
```
