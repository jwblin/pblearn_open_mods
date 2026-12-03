---
id: intro_pfs_practice.numeric_types50
type: code
title: Checking an incubator rack number and its humidity reading
teaches: numeric_types
requires: variables
---

Assign `rack_number` the value `4` and `humidity` the value `55.0`.
Print the type of `rack_number`, then on its own line print the
type of `humidity`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert rack_number == 4 and isinstance(rack_number, int)
assert humidity == 55.0 and isinstance(humidity, float)
```

```solution
rack_number = 4
humidity = 55.0
print(type(rack_number))
print(type(humidity))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
