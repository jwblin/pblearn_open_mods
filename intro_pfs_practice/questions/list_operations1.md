---
id: intro_pfs_practice.list_operations1
type: code
title: Building a list of trial measurements one at a time
teaches: list_operations
requires: lists
---
A series of trial measurements arrive one at a time and need to be collected into a single list. Assign `trials` an empty list, then add `16.9`, `8.4`, `32.9` to it, one at a time. Print `trials`.

```starter
# your code here
```

```expected
[16.9, 8.4, 32.9]
```

```tests
assert trials == [16.9, 8.4, 32.9]
```

```solution
trials = []
trials.append(16.9)
trials.append(8.4)
trials.append(32.9)
print(trials)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
