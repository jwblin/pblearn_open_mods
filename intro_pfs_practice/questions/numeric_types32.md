---
id: intro_pfs_practice.numeric_types32
type: code
title: Checking a plot number and a soil moisture reading
teaches: numeric_types
requires: variables
---

Assign `plot_number` the value `9` and `moisture` the value `31.5`.
Print the type of `plot_number`, then on its own line print the
type of `moisture`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert plot_number == 9 and isinstance(plot_number, int)
assert moisture == 31.5 and isinstance(moisture, float)
```

```solution
plot_number = 9
moisture = 31.5
print(type(plot_number))
print(type(moisture))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
