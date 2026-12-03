---
id: intro_pfs_practice.unit_testing_basic8
type: code
title: Writing an assert to check power dissipated
teaches: unit_testing_basic
requires: functions_intermed
---
An electronics tool wants to confirm a power-dissipation function behaves correctly before trusting it elsewhere. Define a function named `power_dissipated` that takes 2 parameters, `current`, `resistance`, and returns `current ** 2 * resistance`. Using `assert`, check that `power_dissipated(2, 5)` equals `20`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert power_dissipated(3, 4) == 36
```

```solution
def power_dissipated(current, resistance):
    return current ** 2 * resistance


assert power_dissipated(2, 5) == 20
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
