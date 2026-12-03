---
id: intro_pfs_practice.unit_testing_basic15
type: code
title: Writing an assert to check bmi estimate
teaches: unit_testing_basic
requires: functions_intermed
---
A clinical tool wants to confirm a body-mass-index function behaves correctly before trusting it elsewhere. Define a function named `bmi_estimate` that takes 2 parameters, `mass_kg`, `height_m_squared`, and returns `mass_kg / height_m_squared`. Using `assert`, check that `bmi_estimate(70, 4)` equals `17.5`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert bmi_estimate(80, 2) == 40.0
```

```solution
def bmi_estimate(mass_kg, height_m_squared):
    return mass_kg / height_m_squared


assert bmi_estimate(70, 4) == 17.5
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
