---
id: intro_pfs_practice.numeric_types39
type: code
title: Checking a vine row number and its brix reading
teaches: numeric_types
requires: variables
---

Assign `row_number` the value `18` and `brix` the value `21.4`.
Print the type of `row_number`, then on its own line print the
type of `brix`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert row_number == 18 and isinstance(row_number, int)
assert brix == 21.4 and isinstance(brix, float)
```

```solution
row_number = 18
brix = 21.4
print(type(row_number))
print(type(brix))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
