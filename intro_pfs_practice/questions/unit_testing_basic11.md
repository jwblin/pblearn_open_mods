---
id: intro_pfs_practice.unit_testing_basic11
type: code
title: Writing an assert to check density
teaches: unit_testing_basic
requires: functions_intermed
---
A materials tool wants to confirm a density function behaves correctly before trusting it elsewhere. Define a function named `density` that takes 2 parameters, `mass`, `volume`, and returns `mass / volume`. Using `assert`, check that `density(50, 5)` equals `10.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert density(100, 4) == 25.0
```

```solution
def density(mass, volume):
    return mass / volume


assert density(50, 5) == 10.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
