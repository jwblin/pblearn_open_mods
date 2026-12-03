---
id: intro_pfs_practice.booleans36
type: code
title: Checking an antenna array's signal strength against a dropout floor
teaches: booleans
requires: variables
---
A antenna array's reading is `12.0`, checked against a value of `10.0`. Assign `signal` the value `12.0` and `dropout_floor` the value `10.0`. Using a comparison operator, assign `above_floor` the boolean result of whether `signal` exceeds `dropout_floor`, then print `above_floor`.

```starter
# your code here
```

```expected
True
```

```tests
assert signal == 12.0
assert dropout_floor == 10.0
assert above_floor is True
```

```solution
signal = 12.0
dropout_floor = 10.0
above_floor = signal > dropout_floor
print(above_floor)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
