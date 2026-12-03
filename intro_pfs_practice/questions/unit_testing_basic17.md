---
id: intro_pfs_practice.unit_testing_basic17
type: code
title: Writing an assert to check average ph
teaches: unit_testing_basic
requires: functions_intermed
---
A water-quality tool wants to confirm a pH-averaging function behaves correctly before trusting it elsewhere. Define a function named `average_ph` that takes 1 parameter, `readings`, and returns `sum(readings) / len(readings)`. Using `assert`, check that `average_ph([6.0, 7.0, 8.0])` equals `7.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert average_ph([5.0, 6.0, 7.0, 8.0]) == 6.5
```

```solution
def average_ph(readings):
    return sum(readings) / len(readings)


assert average_ph([6.0, 7.0, 8.0]) == 7.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
