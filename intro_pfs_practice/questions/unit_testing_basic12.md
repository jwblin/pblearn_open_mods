---
id: intro_pfs_practice.unit_testing_basic12
type: code
title: Writing an assert to check wave speed
teaches: unit_testing_basic
requires: functions_intermed
---
An acoustics tool wants to confirm a wave-speed function behaves correctly before trusting it elsewhere. Define a function named `wave_speed` that takes 2 parameters, `frequency`, `wavelength`, and returns `frequency * wavelength`. Using `assert`, check that `wave_speed(5, 3)` equals `15`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert wave_speed(8, 2) == 16
```

```solution
def wave_speed(frequency, wavelength):
    return frequency * wavelength


assert wave_speed(5, 3) == 15
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
