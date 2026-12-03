---
id: intro_pfs_practice.arithmetic1-28
type: code
title: Loading cargo pallets minus a rejected set
teaches: arithmetic
requires: numeric_types
---

A warehouse prepared `96` pallets, but `11` failed a weight check
and were pulled. Assign `prepared` the value `96` and `rejected`
the value `11`. Using the subtraction operator, assign `shippable`
the number ready to ship, then print `shippable`.

```starter
# your code here
```

```expected
85
```

```tests
assert prepared == 96
assert rejected == 11
assert shippable == 85
```

```solution
prepared = 96
rejected = 11
shippable = prepared - rejected
print(shippable)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
