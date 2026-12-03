---
id: intro_pfs_practice.unit_testing_basic10
type: code
title: Writing an assert to check mol to mass
teaches: unit_testing_basic
requires: functions_intermed
---
A chemistry tool wants to confirm a moles-to-mass function behaves correctly before trusting it elsewhere. Define a function named `mol_to_mass` that takes 2 parameters, `moles`, `molar_mass`, and returns `moles * molar_mass`. Using `assert`, check that `mol_to_mass(2, 18)` equals `36`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert mol_to_mass(3, 44) == 132
```

```solution
def mol_to_mass(moles, molar_mass):
    return moles * molar_mass


assert mol_to_mass(2, 18) == 36
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
