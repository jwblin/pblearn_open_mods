---
id: intro_pfs_practice.unit_testing_basic14
type: code
title: Writing an assert to check kinetic energy
teaches: unit_testing_basic
requires: functions_intermed
---
A mechanics tool wants to confirm a kinetic-energy function behaves correctly before trusting it elsewhere. Define a function named `kinetic_energy` that takes 2 parameters, `mass`, `velocity`, and returns `0.5 * mass * velocity ** 2`. Using `assert`, check that `kinetic_energy(2, 4)` equals `16.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert kinetic_energy(1, 6) == 18.0
```

```solution
def kinetic_energy(mass, velocity):
    return 0.5 * mass * velocity ** 2


assert kinetic_energy(2, 4) == 16.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
