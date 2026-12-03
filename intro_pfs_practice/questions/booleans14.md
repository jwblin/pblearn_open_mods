---
id: intro_pfs_practice.booleans14
type: code
title: Flagging an overloaded conveyor belt
teaches: booleans
requires: variables
---
A conveyor belt carries `420.0` kg, checked against a rated
capacity of `350.0` kg. Assign `load` the value `420.0` and
`capacity` the value `350.0`. Using a comparison operator, assign
`overloaded` the boolean result of whether `load` exceeds
`capacity`, then print `overloaded`.

```starter
# your code here
```

```expected
True
```

```tests
assert load == 420.0
assert capacity == 350.0
assert overloaded is True
```

```solution
load = 420.0
capacity = 350.0
overloaded = load > capacity
print(overloaded)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
