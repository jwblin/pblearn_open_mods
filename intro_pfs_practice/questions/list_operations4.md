---
id: intro_pfs_practice.list_operations4
type: code
title: Building a list of battery voltages one at a time
teaches: list_operations
requires: lists
---
A series of battery voltages arrive one at a time and need to be collected into a single list. Assign `voltages` an empty list, then add `22.2`, `4.4`, `5.4` to it, one at a time. Print `voltages`.

```starter
# your code here
```

```expected
[22.2, 4.4, 5.4]
```

```tests
assert voltages == [22.2, 4.4, 5.4]
```

```solution
voltages = []
voltages.append(22.2)
voltages.append(4.4)
voltages.append(5.4)
print(voltages)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
