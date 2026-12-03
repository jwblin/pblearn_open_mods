---
id: intro_pfs_practice.numeric_types41
type: code
title: Checking a pipeline section number and its pressure
teaches: numeric_types
requires: variables
---

Assign `section_number` the value `9` and `pressure` the value
`4.2`. Print the type of `section_number`, then on its own line
print the type of `pressure`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert section_number == 9 and isinstance(section_number, int)
assert pressure == 4.2 and isinstance(pressure, float)
```

```solution
section_number = 9
pressure = 4.2
print(type(section_number))
print(type(pressure))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
