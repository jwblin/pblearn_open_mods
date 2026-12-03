---
id: intro_pfs_practice.list_operations25
type: code
title: Removing an item from a list of core depths by index
teaches: list_operations
requires: lists
---
Assign `depths` the list `[12.3, 5.1, 8.4, 33.3]`. A reading at index `0` is known to be bad. Remove it using `.pop(0)`, assigning the removed value to `bad`. Print `depths`.

```starter
# your code here
```

```expected
[5.1, 8.4, 33.3]
```

```tests
assert depths == [5.1, 8.4, 33.3]
assert bad == 12.3
```

```solution
depths = [12.3, 5.1, 8.4, 33.3]
bad = depths.pop(0)
print(depths)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
