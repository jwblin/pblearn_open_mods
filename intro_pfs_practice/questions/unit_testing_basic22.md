---
id: intro_pfs_practice.unit_testing_basic22
type: code
title: Writing two asserts to check joules to calories
teaches: unit_testing_basic
requires: functions_intermed
---
A nutrition-science tool wants to confirm an energy-conversion function behaves correctly before trusting it elsewhere. Define a function named `joules_to_calories` that takes one parameter, `joules`, and returns `joules * 0.239006`. Using `assert`, check both that `joules_to_calories(1)` equals `0.239006` and that `joules_to_calories(100)` equals `23.9006`, two cases you can verify by hand. If both assertions pass, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def joules_to_calories(joules):
    return joules * 0.239006


assert joules_to_calories(1) == 0.239006
assert joules_to_calories(100) == 23.9006
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
