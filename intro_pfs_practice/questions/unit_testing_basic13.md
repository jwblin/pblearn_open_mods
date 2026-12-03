---
id: intro_pfs_practice.unit_testing_basic13
type: code
title: Writing an assert to check ohms law current
teaches: unit_testing_basic
requires: functions_intermed
---
An electronics tool wants to confirm an Ohm's-law current function behaves correctly before trusting it elsewhere. Define a function named `ohms_law_current` that takes 2 parameters, `voltage`, `resistance`, and returns `voltage / resistance`. Using `assert`, check that `ohms_law_current(12, 4)` equals `3.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert ohms_law_current(9, 3) == 3.0
```

```solution
def ohms_law_current(voltage, resistance):
    return voltage / resistance


assert ohms_law_current(12, 4) == 3.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
