---
id: intro_pfs_practice.variables28
type: code
title: Updating an aquifer's drawdown reading
teaches: variables
requires: output
---

Assign the variable `drawdown` the value `1.2`. Then, after a week of
pumping, reassign `drawdown` to `3.4`. Print the final value of
`drawdown`.

```starter
# your code here
```

```expected
3.4
```

```tests
assert drawdown == 3.4
```

```solution
drawdown = 1.2
drawdown = 3.4
print(drawdown)
```

```learn_more
For more information on variables, see Section 2.2.2 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
