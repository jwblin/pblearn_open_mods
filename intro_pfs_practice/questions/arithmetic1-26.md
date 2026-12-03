---
id: intro_pfs_practice.arithmetic1-26
type: code
title: Removing a tared container's weight
teaches: arithmetic
requires: numeric_types
---

A filled sample container weighs `84` grams, and the empty
container (tare) weighs `12` grams. Assign `filled_weight` the value
`84` and `tare` the value `12`. Using the subtraction operator,
assign `net_weight` the sample's net weight, then print
`net_weight`.

```starter
# your code here
```

```expected
72
```

```tests
assert filled_weight == 84
assert tare == 12
assert net_weight == 72
```

```solution
filled_weight = 84
tare = 12
net_weight = filled_weight - tare
print(net_weight)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
