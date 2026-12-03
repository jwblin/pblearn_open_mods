---
id: intro_pfs_practice.list_operations20
type: code
title: Removing an item from a list of battery voltages by index
teaches: list_operations
requires: lists
---
Assign `voltages` the list `[14.9, 19.9, 33.8, 2.1]`. A reading at index `3` is known to be bad. Remove it using `.pop(3)`, assigning the removed value to `bad`. Print `voltages`.

```starter
# your code here
```

```expected
[14.9, 19.9, 33.8]
```

```tests
assert voltages == [14.9, 19.9, 33.8]
assert bad == 2.1
```

```solution
voltages = [14.9, 19.9, 33.8, 2.1]
bad = voltages.pop(3)
print(voltages)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
