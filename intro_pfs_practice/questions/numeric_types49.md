---
id: intro_pfs_practice.numeric_types49
type: code
title: Checking a river gauge number and its discharge reading
teaches: numeric_types
requires: variables
---

Assign `gauge_number` the value `31` and `discharge` the value
`14.6`. Print the type of `gauge_number`, then on its own line
print the type of `discharge`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert gauge_number == 31 and isinstance(gauge_number, int)
assert discharge == 14.6 and isinstance(discharge, float)
```

```solution
gauge_number = 31
discharge = 14.6
print(type(gauge_number))
print(type(discharge))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
