---
id: intro_pfs_practice.list_operations18
type: code
title: Adding one batch of seismic readings onto another
teaches: list_operations
requires: lists
---
Two batches of seismic readings were collected separately: `batch1 = [10.0, 13.6]` and `batch2 = [2.2, 14.3]`. Assign those two lists. The readings in `batch2` need to be added onto the end of `batch1`, in order. Update `batch1` so it contains its own readings followed by all of `batch2`'s readings, then print `batch1`.

```starter
# your code here
```

```expected
[10.0, 13.6, 2.2, 14.3]
```

```tests
assert batch1 == [10.0, 13.6, 2.2, 14.3]
assert batch2 == [2.2, 14.3]
```

```solution
batch1 = [10.0, 13.6]
batch2 = [2.2, 14.3]
batch1.extend(batch2)
print(batch1)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
