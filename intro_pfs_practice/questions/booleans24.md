---
id: intro_pfs_practice.booleans24
type: code
title: Checking an incubator's humidity against a tolerance band edge
teaches: booleans
requires: variables
---
An incubator's humidity reads `64.0` percent, checked against an
upper tolerance edge of `65.0` percent. Assign `humidity` the value
`64.0` and `upper_edge` the value `65.0`. Using a comparison
operator, assign `within_edge` the boolean result of whether
`humidity` is less than or equal to `upper_edge`, then print
`within_edge`.

```starter
# your code here
```

```expected
True
```

```tests
assert humidity == 64.0
assert upper_edge == 65.0
assert within_edge is True
```

```solution
humidity = 64.0
upper_edge = 65.0
within_edge = humidity <= upper_edge
print(within_edge)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
