---
id: intro_pfs_practice.for_loops_basic7
type: code
title: Counting low readings at a quarry with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A quarry records `4` dust readings: `84`, `112`, `80`, `96`. A reading is flagged whenever it is below `100`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[84, 112, 80, 96]`, add `1` to `flagged` whenever the reading is below `100`. Print `flagged`.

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
for reading in [84, 112, 80, 96]:
    if reading < 100:
        flagged += 1
print(flagged)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
