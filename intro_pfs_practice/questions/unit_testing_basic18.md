---
id: intro_pfs_practice.unit_testing_basic18
type: code
title: Writing an assert to check gear ratio
teaches: unit_testing_basic
requires: functions_intermed
---
A drivetrain tool wants to confirm a gear-ratio function behaves correctly before trusting it elsewhere. Define a function named `gear_ratio` that takes 2 parameters, `driver_teeth`, `driven_teeth`, and returns `driver_teeth / driven_teeth`. Using `assert`, check that `gear_ratio(40, 20)` equals `2.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert gear_ratio(60, 15) == 4.0
```

```solution
def gear_ratio(driver_teeth, driven_teeth):
    return driver_teeth / driven_teeth


assert gear_ratio(40, 20) == 2.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
