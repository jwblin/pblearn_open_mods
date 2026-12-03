---
id: intro_pfs_practice.variables11
type: code
title: Updating a reactor core temperature
teaches: variables
requires: output
---

Assign the variable `temp` the value `310.5`. Then, after the
coolant kicked in, reassign `temp` to `298.2`. Print the final value
of `temp`.

```starter
# your code here
```

```expected
298.2
```

```tests
assert temp == 298.2
```

```solution
temp = 310.5
temp = 298.2
print(temp)
```

```learn_more
For more information on variables, see Section 2.2.2 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
