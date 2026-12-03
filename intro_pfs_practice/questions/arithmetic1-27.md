---
id: intro_pfs_practice.arithmetic1-27
type: code
title: Counting vaccine doses across cold-storage boxes
teaches: arithmetic
requires: numeric_types
---

A clinic has `14` boxes of `20` vaccine doses each. Assign `boxes`
the value `14` and `per_box` the value `20`. Using the
multiplication operator, assign `total_doses` the total count, then
print `total_doses`.

```starter
# your code here
```

```expected
280
```

```tests
assert boxes == 14
assert per_box == 20
assert total_doses == 280
```

```solution
boxes = 14
per_box = 20
total_doses = boxes * per_box
print(total_doses)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
