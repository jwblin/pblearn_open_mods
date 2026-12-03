---
id: intro_pfs_practice.unit_testing_basic23
type: code
title: Writing two asserts to check psi to pascal
teaches: unit_testing_basic
requires: functions_intermed
---
A pressure-instrumentation tool wants to confirm a unit-conversion function behaves correctly before trusting it elsewhere. Define a function named `psi_to_pascal` that takes one parameter, `psi`, and returns `psi * 6894.76`. Using `assert`, check both that `psi_to_pascal(1)` equals `6894.76` and that `psi_to_pascal(2)` equals `13789.52`, two cases you can verify by hand. If both assertions pass, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def psi_to_pascal(psi):
    return psi * 6894.76


assert psi_to_pascal(1) == 6894.76
assert psi_to_pascal(2) == 13789.52
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
