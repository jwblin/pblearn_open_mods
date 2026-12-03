---
id: intro_pfs_practice.for_loops_basic17
type: code
title: Counting low readings at a refinery with a for loop
teaches: for_loops_basic
requires: conditionals, lists
---
A refinery records `5` pressure readings: `81`, `84`, `114`, `98`, `111`. A reading is flagged whenever it is below `95`. Assign `flagged` the value `0`. Using a `for` loop that iterates directly over the list `[81, 84, 114, 98, 111]`, add `1` to `flagged` whenever the reading is below `95`. Print `flagged`.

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
for reading in [81, 84, 114, 98, 111]:
    if reading < 95:
        flagged += 1
print(flagged)
```

```learn_more
For more information on `for` loops, see Sections 6.2.3 and
6.2.5 in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
