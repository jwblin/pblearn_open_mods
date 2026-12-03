---
id: intro_pfs_practice.variables1
type: code
title: Recording and updating a pressure reading
teaches: variables
requires: output
---

Assign the variable `pressure` the value `101.2`. Then, as if the
gauge had just been recalibrated, reassign `pressure` to `101.9`.
Print the final value of `pressure`.

```starter
# your code here
```

```expected
101.9
```

```tests
assert pressure == 101.9
```

```solution
pressure = 101.2
pressure = 101.9
print(pressure)
```

```learn_more
For more information on variables, see Section 2.2.2 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
