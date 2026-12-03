---
id: intro_pfs_practice.numeric_types29
type: code
title: Checking a bolt count and a torque value
teaches: numeric_types
requires: variables
---

Assign `bolt_count` the value `6` and `torque` the value `45.5`.
Print the type of `bolt_count`, then on its own line print the type
of `torque`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert bolt_count == 6 and isinstance(bolt_count, int)
assert torque == 45.5 and isinstance(torque, float)
```

```solution
bolt_count = 6
torque = 45.5
print(type(bolt_count))
print(type(torque))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
