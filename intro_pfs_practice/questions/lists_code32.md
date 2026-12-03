---
id: intro_pfs_practice.lists_code32
type: code
title: Reversing a list of vibration readings
teaches: lists
requires: variables
---
Assign `vibration` the list `[3.9, 37.1, 4.0, 16.4, 3.5]`. Print the list in reverse order, without writing a loop.

```starter
# your code here
```

```expected
[3.5, 16.4, 4.0, 37.1, 3.9]
```

```tests
assert vibration == [3.9, 37.1, 4.0, 16.4, 3.5]
```

```solution
vibration = [3.9, 37.1, 4.0, 16.4, 3.5]
print(vibration[::-1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
