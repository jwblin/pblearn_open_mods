---
id: intro_pfs_practice.unit_testing_basic2
type: code
title: Writing an assert to check triangle area
teaches: unit_testing_basic
requires: functions_intermed
---
A drafting tool wants to confirm a triangle-area function behaves correctly before trusting it elsewhere. Define a function named `triangle_area` that takes 2 parameters, `base`, `height`, and returns `0.5 * base * height`. Using `assert`, check that `triangle_area(6, 4)` equals `12.0`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert triangle_area(10, 3) == 15.0
```

```solution
def triangle_area(base, height):
    return 0.5 * base * height


assert triangle_area(6, 4) == 12.0
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
