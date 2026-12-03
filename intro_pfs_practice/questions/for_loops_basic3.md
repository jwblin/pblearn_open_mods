---
id: intro_pfs_practice.for_loops_basic3
type: code
title: Counting low readings at a river station with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A river station records `6` flow readings: `104`, `109`, `97`, `114`, `117`, `102`. A reading is flagged whenever it is below `95`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[104, 109, 97, 114, 117, 102]`, add `1` to `flagged` whenever the reading is below `95`. Print `flagged`.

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
for reading in [104, 109, 97, 114, 117, 102]:
    if reading < 95:
        flagged += 1
print(flagged)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
