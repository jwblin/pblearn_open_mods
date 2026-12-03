---
id: intro_pfs_practice.for_loops_basic21
type: code
title: Counting high readings at a landfill with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A landfill records `4` methane readings: `97`, `85`, `112`, `102`. A reading is flagged whenever it is above `105`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[97, 85, 112, 102]`, add `1` to `flagged` whenever the reading is above `105`. Print `flagged`.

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
for reading in [97, 85, 112, 102]:
    if reading > 105:
        flagged += 1
print(flagged)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
