---
id: intro_pfs_practice.numeric_types42
type: code
title: Checking a telescope frame number and exposure time
teaches: numeric_types
requires: variables
---

Assign `frame_number` the value `88` and `exposure` the value
`30.0`. Print the type of `frame_number`, then on its own line
print the type of `exposure`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert frame_number == 88 and isinstance(frame_number, int)
assert exposure == 30.0 and isinstance(exposure, float)
```

```solution
frame_number = 88
exposure = 30.0
print(type(frame_number))
print(type(exposure))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
