---
id: intro_pfs_practice.list_operations32
type: code
title: Inserting a battery voltage at a specific position
teaches: list_operations
requires: lists
---
Assign `voltages` the list `[4.4, 11.2, 19.4, 32.1]`. A missed reading, `30.5`, needs to be inserted at index `2` without overwriting anything. Use `.insert()`, then print `voltages`.

```starter
# your code here
```

```expected
[4.4, 11.2, 30.5, 19.4, 32.1]
```

```tests
assert voltages == [4.4, 11.2, 30.5, 19.4, 32.1]
```

```solution
voltages = [4.4, 11.2, 19.4, 32.1]
voltages.insert(2, 30.5)
print(voltages)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
