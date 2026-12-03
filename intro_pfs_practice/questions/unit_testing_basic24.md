---
id: intro_pfs_practice.unit_testing_basic24
type: code
title: Writing two asserts to check liters to gallons
teaches: unit_testing_basic
requires: functions_intermed
---
A fuel-systems tool wants to confirm a volume-conversion function behaves correctly before trusting it elsewhere. Define a function named `liters_to_gallons` that takes one parameter, `liters`, and returns `liters * 0.264172`. Using `assert`, check both that `liters_to_gallons(1)` equals `0.264172` and that `liters_to_gallons(100)` equals `26.4172`, two cases you can verify by hand. If both assertions pass, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def liters_to_gallons(liters):
    return liters * 0.264172


assert liters_to_gallons(1) == 0.264172
assert liters_to_gallons(100) == 26.4172
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
