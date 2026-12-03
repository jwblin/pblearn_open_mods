---
id: intro_pfs_practice.list_operations29
type: code
title: Removing and returning the last trial measurement
teaches: list_operations
requires: lists
---
Assign `trials` the list `[6.1, 32.1, 4.1]`. Remove and store the last item using `.pop()`, assigning it to `removed`. Print `removed`, then print `trials`.

```starter
# your code here
```

```expected
4.1
[6.1, 32.1]
```

```tests
assert removed == 4.1
assert trials == [6.1, 32.1]
```

```solution
trials = [6.1, 32.1, 4.1]
removed = trials.pop()
print(removed)
print(trials)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
