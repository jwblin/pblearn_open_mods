---
id: intro_pfs_practice.unit_testing_basic7
type: code
title: Writing an assert to check median of three
teaches: unit_testing_basic
requires: functions_intermed
---
A statistics tool wants to confirm a median function behaves correctly before trusting it elsewhere. Define a function named `median_of_three` that takes 3 parameters, `a`, `b`, `c`, and returns `sorted([a, b, c])[1]`. Using `assert`, check that `median_of_three(3, 1, 2)` equals `2`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert median_of_three(9, 2, 5) == 5
```

```solution
def median_of_three(a, b, c):
    return sorted([a, b, c])[1]


assert median_of_three(3, 1, 2) == 2
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
