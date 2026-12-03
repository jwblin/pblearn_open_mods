---
id: intro_pfs_practice.numeric_types34
type: code
title: Checking a batch number and a pH reading
teaches: numeric_types
requires: variables
---

Assign `batch_number` the value `21` and `ph` the value `6.9`.
Print the type of `batch_number`, then on its own line print the
type of `ph`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert batch_number == 21 and isinstance(batch_number, int)
assert ph == 6.9 and isinstance(ph, float)
```

```solution
batch_number = 21
ph = 6.9
print(type(batch_number))
print(type(ph))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
