---
id: intro_pfs_practice.unit_testing_basic28
type: code
title: Writing an assert with a custom failure message (compound dilution)
teaches: unit_testing_basic
requires: functions_intermed
---
A chemistry tool wants to confirm a dilution function behaves correctly before trusting it elsewhere. Define a function named `compound_dilution` that takes 2 parameters, `stock_concentration`, `dilution_factor`, and returns `stock_concentration / dilution_factor`. Using `assert`, check that `compound_dilution(100, 4)` equals `25.0`, a case you can verify by hand, and give the assertion the message `"dilution calculation is wrong"` (shown only if the check fails). If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def compound_dilution(stock_concentration, dilution_factor):
    return stock_concentration / dilution_factor


assert compound_dilution(100, 4) == 25.0, "dilution calculation is wrong"
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
