---
id: intro_pfs_practice.numeric_types48
type: code
title: Checking a vineyard block number and its yield estimate
teaches: numeric_types
requires: variables
---

Assign `block_number` the value `12` and `yield_estimate` the value
`3.8`. Print the type of `block_number`, then on its own line print
the type of `yield_estimate`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert block_number == 12 and isinstance(block_number, int)
assert yield_estimate == 3.8 and isinstance(yield_estimate, float)
```

```solution
block_number = 12
yield_estimate = 3.8
print(type(block_number))
print(type(yield_estimate))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
