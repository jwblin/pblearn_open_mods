---
id: intro_pfs_practice.unit_testing_basic5
type: code
title: Writing an assert to check box volume
teaches: unit_testing_basic
requires: functions_intermed
---
A packaging tool wants to confirm a box-volume function behaves correctly before trusting it elsewhere. Define a function named `box_volume` that takes 3 parameters, `length`, `width`, `height`, and returns `length * width * height`. Using `assert`, check that `box_volume(2, 3, 4)` equals `24`, a case you can verify by hand. If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```tests
assert box_volume(5, 5, 2) == 50
```

```solution
def box_volume(length, width, height):
    return length * width * height


assert box_volume(2, 3, 4) == 24
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
