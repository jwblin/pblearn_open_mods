---
id: intro_pfs_practice.numeric_types40
type: code
title: Checking a dive number and a depth reading
teaches: numeric_types
requires: variables
---

Assign `dive_number` the value `11` and `depth` the value `28.6`.
Print the type of `dive_number`, then on its own line print the
type of `depth`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert dive_number == 11 and isinstance(dive_number, int)
assert depth == 28.6 and isinstance(depth, float)
```

```solution
dive_number = 11
depth = 28.6
print(type(dive_number))
print(type(depth))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
