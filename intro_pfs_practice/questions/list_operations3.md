---
id: intro_pfs_practice.list_operations3
type: code
title: Building a list of soil samples one at a time
teaches: list_operations
requires: lists
---
A series of soil samples arrive one at a time and need to be collected into a single list. Assign `samples` an empty list, then add `3.8`, `25.9`, `2.8` to it, one at a time. Print `samples`.

```starter
# your code here
```

```expected
[3.8, 25.9, 2.8]
```

```tests
assert samples == [3.8, 25.9, 2.8]
```

```solution
samples = []
samples.append(3.8)
samples.append(25.9)
samples.append(2.8)
print(samples)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
