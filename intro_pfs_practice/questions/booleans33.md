---
id: intro_pfs_practice.booleans33
type: code
title: Checking an aquifer's drawdown against a recovery limit
teaches: booleans
requires: variables
---
A aquifer's reading is `7.8`, checked against a value of `8.0`. Assign `drawdown` the value `7.8` and `recovery_limit` the value `8.0`. Using a comparison operator, assign `within_recovery` the boolean result of whether `drawdown` is at most `recovery_limit`, then print `within_recovery`.

```starter
# your code here
```

```expected
True
```

```tests
assert drawdown == 7.8
assert recovery_limit == 8.0
assert within_recovery is True
```

```solution
drawdown = 7.8
recovery_limit = 8.0
within_recovery = drawdown <= recovery_limit
print(within_recovery)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
