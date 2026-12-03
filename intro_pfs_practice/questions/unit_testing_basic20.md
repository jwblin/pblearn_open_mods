---
id: intro_pfs_practice.unit_testing_basic20
type: code
title: Writing an assert to check convert pressure kpa to atm
teaches: unit_testing_basic
requires: functions_intermed
---
A meteorology tool wants to confirm a pressure-conversion function behaves correctly before trusting it elsewhere. Define a function named `convert_pressure_kpa_to_atm` that takes 1 parameter, `kpa`, and returns `kpa / 101.325`. Using `assert`, check that `convert_pressure_kpa_to_atm(101.325)` equals `1.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert convert_pressure_kpa_to_atm(202.65) == 2.0
```

```solution
def convert_pressure_kpa_to_atm(kpa):
    return kpa / 101.325


assert convert_pressure_kpa_to_atm(101.325) == 1.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
