---
id: intro_pfs_practice.arithmetic1-20
type: code
title: Prepping water samples minus a contaminated set
teaches: arithmetic
requires: numeric_types
---

A lab collected `48` water samples, but `5` were contaminated and
discarded. Assign `collected` the value `48` and `discarded` the
value `5`. Using the subtraction operator, assign `usable` the
number of usable samples, then print `usable`.

```starter
# your code here
```

```expected
43
```

```tests
assert collected == 48
assert discarded == 5
assert usable == 43
```

```solution
collected = 48
discarded = 5
usable = collected - discarded
print(usable)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
