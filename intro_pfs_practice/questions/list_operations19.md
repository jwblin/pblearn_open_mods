---
id: intro_pfs_practice.list_operations19
type: code
title: Removing and returning the last soil sample
teaches: list_operations
requires: lists
---
Assign `samples` the list `[32.7, 49.7, 41.3]`. Remove and store the last item using `.pop()`, assigning it to `removed`. Print `removed`, then print `samples`.

```starter
# your code here
```

```expected
41.3
[32.7, 49.7]
```

```tests
assert removed == 41.3
assert samples == [32.7, 49.7]
```

```solution
samples = [32.7, 49.7, 41.3]
removed = samples.pop()
print(removed)
print(samples)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
