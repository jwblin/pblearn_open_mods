---
id: intro_pfs_practice.unit_testing_basic1
type: code
title: Writing an assert to check fahrenheit to celsius
teaches: unit_testing_basic
requires: functions_intermed
---
A lab wants to confirm a temperature-conversion function behaves correctly before trusting it elsewhere. Define a function named `fahrenheit_to_celsius` that takes 1 parameter, `fahrenheit`, and returns `(fahrenheit - 32) * 5 / 9`. Using `assert`, check that `fahrenheit_to_celsius(32)` equals `0.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert fahrenheit_to_celsius(212) == 100.0
```

```solution
def fahrenheit_to_celsius(fahrenheit):
    return (fahrenheit - 32) * 5 / 9


assert fahrenheit_to_celsius(32) == 0.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
