---
id: intro_pfs_practice.booleans13
type: code
title: Flagging a coolant loop below minimum flow
teaches: booleans
requires: variables
---
A coolant loop's flow rate is `18.0` L/min, checked against a
minimum of `20.0` L/min. Assign `flow` the value `18.0` and
`minimum` the value `20.0`. Using a comparison operator, assign
`below_minimum` the boolean result of whether `flow` is less than
`minimum`, then print `below_minimum`.

```starter
# your code here
```

```expected
True
```

```tests
assert flow == 18.0
assert minimum == 20.0
assert below_minimum is True
```

```solution
flow = 18.0
minimum = 20.0
below_minimum = flow < minimum
print(below_minimum)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
