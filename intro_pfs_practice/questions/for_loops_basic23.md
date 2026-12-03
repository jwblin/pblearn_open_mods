---
id: intro_pfs_practice.for_loops_basic23
type: code
title: Counting low readings at a aviary with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A aviary records `6` temperature readings: `113`, `80`, `98`, `95`, `91`, `109`. A reading is flagged whenever it is below `95`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[113, 80, 98, 95, 91, 109]`, add `1` to `flagged` whenever the reading is below `95`. Print `flagged`.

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
for reading in [113, 80, 98, 95, 91, 109]:
    if reading < 95:
        flagged += 1
print(flagged)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
