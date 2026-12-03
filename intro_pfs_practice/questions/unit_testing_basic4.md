---
id: intro_pfs_practice.unit_testing_basic4
type: code
title: Writing an assert to check km to miles
teaches: unit_testing_basic
requires: functions_intermed
---
A navigation tool wants to confirm a distance-conversion function behaves correctly before trusting it elsewhere. Define a function named `km_to_miles` that takes 1 parameter, `km`, and returns `km * 0.621371`. Using `assert`, check that `km_to_miles(10)` equals `6.21371`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert km_to_miles(1000) == 621.371
```

```solution
def km_to_miles(km):
    return km * 0.621371


assert km_to_miles(10) == 6.21371
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
