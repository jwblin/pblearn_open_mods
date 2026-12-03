---
id: intro_pfs_practice.lists_code29
type: code
title: Reversing a list of pressure readings
teaches: lists
requires: variables
---
Assign `pressures` the list `[43.4, 45.2, 9.1, 1.1, 20.1]`. Print the list in reverse order, without writing a loop.

```starter
# your code here
```

```expected
[20.1, 1.1, 9.1, 45.2, 43.4]
```

```tests
assert pressures == [43.4, 45.2, 9.1, 1.1, 20.1]
```

```solution
pressures = [43.4, 45.2, 9.1, 1.1, 20.1]
print(pressures[::-1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
