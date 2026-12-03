---
id: intro_pfs_practice.variables31
type: code
title: Updating a turbine's rotational speed
teaches: variables
requires: output
---

Assign the variable `rpm` the value `1200.0`. Then, after the
governor adjusted it, reassign `rpm` to `1500.0`. Print the final
value of `rpm`.

```starter
# your code here
```

```expected
1500.0
```

```tests
assert rpm == 1500.0
```

```solution
rpm = 1200.0
rpm = 1500.0
print(rpm)
```

```learn_more
For more information on variables, see Section 2.2.2 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
