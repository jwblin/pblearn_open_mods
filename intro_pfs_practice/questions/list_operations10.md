---
id: intro_pfs_practice.list_operations10
type: code
title: Adding one batch of tide heights onto another
teaches: list_operations
requires: lists
---
Two batches of tide heights were collected separately: `batch1 = [11.4, 2.2]` and `batch2 = [2.1, 4.9]`. Assign those two lists. The readings in `batch2` need to be added onto the end of `batch1`, in order. Update `batch1` so it contains its own readings followed by all of `batch2`'s readings, then print `batch1`.

```starter
# your code here
```

```expected
[11.4, 2.2, 2.1, 4.9]
```

```tests
assert batch1 == [11.4, 2.2, 2.1, 4.9]
assert batch2 == [2.1, 4.9]
```

```solution
batch1 = [11.4, 2.2]
batch2 = [2.1, 4.9]
batch1.extend(batch2)
print(batch1)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
