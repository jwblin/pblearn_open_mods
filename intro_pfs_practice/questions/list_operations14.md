---
id: intro_pfs_practice.list_operations14
type: code
title: Adding one batch of sensor readings onto another
teaches: list_operations
requires: lists
---
Two batches of sensor readings were collected separately: `batch1 = [2.4, 10.7]` and `batch2 = [4.1, 7.5]`. Assign those two lists. The readings in `batch2` need to be added onto the end of `batch1`, in order. Update `batch1` so it contains its own readings followed by all of `batch2`'s readings, then print `batch1`.

```starter
# your code here
```

```expected
[2.4, 10.7, 4.1, 7.5]
```

```tests
assert batch1 == [2.4, 10.7, 4.1, 7.5]
assert batch2 == [4.1, 7.5]
```

```solution
batch1 = [2.4, 10.7]
batch2 = [4.1, 7.5]
batch1.extend(batch2)
print(batch1)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
