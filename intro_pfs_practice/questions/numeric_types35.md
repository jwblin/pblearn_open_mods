---
id: intro_pfs_practice.numeric_types35
type: code
title: Checking a core sample number and its density
teaches: numeric_types
requires: variables
---

Assign `core_number` the value `5` and `density` the value `2.65`.
Print the type of `core_number`, then on its own line print the
type of `density`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert core_number == 5 and isinstance(core_number, int)
assert density == 2.65 and isinstance(density, float)
```

```solution
core_number = 5
density = 2.65
print(type(core_number))
print(type(density))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
