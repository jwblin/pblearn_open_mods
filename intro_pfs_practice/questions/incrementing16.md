---
id: intro_pfs_practice.incrementing16
type: code
title: Updating a value with the -= operator (reservoir_level)
teaches: incrementing
requires: arithmetic
---
A dam's spillway reduces reservoir level by `10` cm during a release. Assign `reservoir_level` the value `150`. Using the `-=` operator, update `reservoir_level`, then print it.

```starter
# your code here
```

```expected
140
```

```tests
assert reservoir_level == 140
```

```solution
reservoir_level = 150
reservoir_level -= 10
print(reservoir_level)
```
