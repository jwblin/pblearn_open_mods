---
id: intro_pfs_practice.numeric_types38
type: code
title: Checking a circuit number and a current reading
teaches: numeric_types
requires: variables
---

Assign `circuit_number` the value `7` and `current` the value
`1.5`. Print the type of `circuit_number`, then on its own line
print the type of `current`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert circuit_number == 7 and isinstance(circuit_number, int)
assert current == 1.5 and isinstance(current, float)
```

```solution
circuit_number = 7
current = 1.5
print(type(circuit_number))
print(type(current))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
