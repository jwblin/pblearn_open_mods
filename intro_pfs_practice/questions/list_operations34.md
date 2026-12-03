---
id: intro_pfs_practice.list_operations34
type: code
title: Removing and returning the last seismic reading
teaches: list_operations
requires: lists
---
Assign `seismic` the list `[5.2, 6.0, 17.8]`. Remove and store the last item using `.pop()`, assigning it to `removed`. Print `removed`, then print `seismic`.

```starter
# your code here
```

```expected
17.8
[5.2, 6.0]
```

```tests
assert removed == 17.8
assert seismic == [5.2, 6.0]
```

```solution
seismic = [5.2, 6.0, 17.8]
removed = seismic.pop()
print(removed)
print(seismic)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
