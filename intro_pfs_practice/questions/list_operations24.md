---
id: intro_pfs_practice.list_operations24
type: code
title: Removing and returning the last pH reading
teaches: list_operations
requires: lists
---
Assign `ph` the list `[49.3, 34.5, 19.6]`. Remove and store the last item using `.pop()`, assigning it to `removed`. Print `removed`, then print `ph`.

```starter
# your code here
```

```expected
19.6
[49.3, 34.5]
```

```tests
assert removed == 19.6
assert ph == [49.3, 34.5]
```

```solution
ph = [49.3, 34.5, 19.6]
removed = ph.pop()
print(removed)
print(ph)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
