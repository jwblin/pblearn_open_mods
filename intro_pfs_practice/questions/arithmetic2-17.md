---
id: intro_pfs_practice.arithmetic2-17
type: code
title: Subtracting a discount from a scaled parts order
teaches: arithmetic
requires: numeric_types
---

An order of `12` sensors at `3` units each is reduced by a bulk
discount of `5` units. Assign `batches` the value `12`,
`per_batch` the value `3`, and `discount` the value `5`. Assign
`net_units` using one expression, then print `net_units`.

```starter
# your code here
```

```expected
31
```

```tests
assert batches == 12
assert per_batch == 3
assert discount == 5
assert net_units == 31
```

```solution
batches = 12
per_batch = 3
discount = 5
net_units = batches * per_batch - discount
print(net_units)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
