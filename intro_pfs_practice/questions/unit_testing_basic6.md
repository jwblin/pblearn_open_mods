---
id: intro_pfs_practice.unit_testing_basic6
type: code
title: Writing an assert to check simple interest
teaches: unit_testing_basic
requires: functions_intermed
---
A finance-themed engineering tool wants to confirm an interest-calculation function behaves correctly before trusting it elsewhere. Define a function named `simple_interest` that takes 3 parameters, `principal`, `rate`, `years`, and returns `principal * rate * years`. Using `assert`, check that `simple_interest(1000, 0.05, 2)` equals `100.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert simple_interest(2000, 0.04, 3) == 240.0
```

```solution
def simple_interest(principal, rate, years):
    return principal * rate * years


assert simple_interest(1000, 0.05, 2) == 100.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
