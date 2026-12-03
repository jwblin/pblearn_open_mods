---
id: intro_pfs_practice.unit_testing_basic3
type: code
title: Writing an assert to check circle circumference
teaches: unit_testing_basic
requires: functions_intermed
---
A machine shop wants to confirm a circle-circumference function behaves correctly before trusting it elsewhere. Define a function named `circle_circumference` that takes 1 parameter, `radius`, and returns `2 * 3.14159 * radius`. Using `assert`, check that `circle_circumference(1)` equals `6.28318`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert circle_circumference(10) == 62.8318
```

```solution
def circle_circumference(radius):
    return 2 * 3.14159 * radius


assert circle_circumference(1) == 6.28318
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
