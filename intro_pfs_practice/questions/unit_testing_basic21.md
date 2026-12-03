---
id: intro_pfs_practice.unit_testing_basic21
type: code
title: Writing two asserts to check feet to meters
teaches: unit_testing_basic
requires: functions_intermed
---
A surveying tool wants to confirm a length-conversion function behaves correctly before trusting it elsewhere. Define a function named `feet_to_meters` that takes one parameter, `feet`, and returns `feet * 0.3048`. Using `assert`, check both that `feet_to_meters(1)` equals `0.3048` and that `feet_to_meters(10)` equals `3.048`, two cases you can verify by hand. If both assertions pass, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def feet_to_meters(feet):
    return feet * 0.3048


assert feet_to_meters(1) == 0.3048
assert feet_to_meters(10) == 3.048
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
