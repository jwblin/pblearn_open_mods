---
id: intro_pfs_practice.for_loops_basic1
type: code
title: Counting high readings at a lab with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A lab records `6` pressure readings: `87`, `89`, `114`, `99`, `115`, `101`. A reading is flagged whenever it is above `95`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[87, 89, 114, 99, 115, 101]`, add `1` to `flagged` whenever the reading is above `95`. Print `flagged`.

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
for reading in [87, 89, 114, 99, 115, 101]:
    if reading > 95:
        flagged += 1
print(flagged)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
