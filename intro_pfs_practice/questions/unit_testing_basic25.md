---
id: intro_pfs_practice.unit_testing_basic25
type: code
title: Writing two asserts to check newtons to pounds
teaches: unit_testing_basic
requires: functions_intermed
---
A structural tool wants to confirm a force-conversion function behaves correctly before trusting it elsewhere. Define a function named `newtons_to_pounds` that takes one parameter, `newtons`, and returns `newtons * 0.224809`. Using `assert`, check both that `newtons_to_pounds(1)` equals `0.224809` and that `newtons_to_pounds(10)` equals `2.24809`, two cases you can verify by hand. If both assertions pass, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def newtons_to_pounds(newtons):
    return newtons * 0.224809


assert newtons_to_pounds(1) == 0.224809
assert newtons_to_pounds(10) == 2.24809
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
