---
id: intro_pfs_practice.unit_testing_basic19
type: code
title: Writing an assert to check total load
teaches: unit_testing_basic
requires: functions_intermed
---
A structural tool wants to confirm a load-summing function behaves correctly before trusting it elsewhere. Define a function named `total_load` that takes 1 parameter, `weights`, and returns `sum(weights)`. Using `assert`, check that `total_load([100, 200, 150])` equals `450`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert total_load([50, 75, 25, 50]) == 200
```

```solution
def total_load(weights):
    return sum(weights)


assert total_load([100, 200, 150]) == 450
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
