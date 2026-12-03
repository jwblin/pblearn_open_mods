---
id: intro_pfs_practice.numeric_types36
type: code
title: Checking a trap number and a catch mass
teaches: numeric_types
requires: variables
---

Assign `trap_number` the value `14` and `catch_mass` the value
`3.2`. Print the type of `trap_number`, then on its own line print
the type of `catch_mass`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert trap_number == 14 and isinstance(trap_number, int)
assert catch_mass == 3.2 and isinstance(catch_mass, float)
```

```solution
trap_number = 14
catch_mass = 3.2
print(type(trap_number))
print(type(catch_mass))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
