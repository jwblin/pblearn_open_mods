---
id: intro_pfs_practice.unit_testing_basic16
type: code
title: Writing an assert to check total rainfall
teaches: unit_testing_basic
requires: functions_intermed
---
A hydrology tool wants to confirm a rainfall-total function behaves correctly before trusting it elsewhere. Define a function named `total_rainfall` that takes 1 parameter, `daily_readings`, and returns `sum(daily_readings)`. Using `assert`, check that `total_rainfall([1.0, 2.0, 3.0])` equals `6.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert total_rainfall([0.5, 0.5, 1.0, 2.0]) == 4.0
```

```solution
def total_rainfall(daily_readings):
    return sum(daily_readings)


assert total_rainfall([1.0, 2.0, 3.0]) == 6.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
