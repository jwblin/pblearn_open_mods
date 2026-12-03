---
id: intro_pfs_practice.unit_testing_basic9
type: code
title: Writing an assert to check free fall distance
teaches: unit_testing_basic
requires: functions_intermed
---
A physics tool wants to confirm a free-fall-distance function (using `g = 10`) behaves correctly before trusting it elsewhere. Define a function named `free_fall_distance` that takes 1 parameter, `time`, and returns `0.5 * 10 * time ** 2`. Using `assert`, check that `free_fall_distance(2)` equals `20.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert free_fall_distance(4) == 80.0
```

```solution
def free_fall_distance(time):
    return 0.5 * 10 * time ** 2


assert free_fall_distance(2) == 20.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
