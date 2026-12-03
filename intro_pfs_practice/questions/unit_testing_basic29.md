---
id: intro_pfs_practice.unit_testing_basic29
type: code
title: Writing an assert with a custom failure message (total resistance series)
teaches: unit_testing_basic
requires: functions_intermed
---
An electronics tool wants to confirm a series-resistance function behaves correctly before trusting it elsewhere. Define a function named `total_resistance_series` that takes 3 parameters, `r1`, `r2`, `r3`, and returns `r1 + r2 + r3`. Using `assert`, check that `total_resistance_series(10, 20, 30)` equals `60`, a case you can verify by hand, and give the assertion the message `"series resistance calculation is wrong"` (shown only if the check fails). If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def total_resistance_series(r1, r2, r3):
    return r1 + r2 + r3


assert total_resistance_series(10, 20, 30) == 60, "series resistance calculation is wrong"
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
