---
id: intro_pfs_practice.list_operations12
type: code
title: Building a list of absolute radiation counts
teaches: list_operations
requires: lists, for_loops_basic
---
A list of radiation counts, `[-0.7, 8.5, -2.8, -5.0, -6.4]`, mixes positive and negative values. Assign `counts` that list. Using a loop, build up `magnitudes`, a new list where each negative value in `counts` is replaced by its positive equivalent and each positive value is kept as-is, in order, starting from an empty list. Print `magnitudes`.

```starter
# your code here
```

```expected
[0.7, 8.5, 2.8, 5.0, 6.4]
```

```tests
assert counts == [-0.7, 8.5, -2.8, -5.0, -6.4]
assert magnitudes == [0.7, 8.5, 2.8, 5.0, 6.4]
```

```solution
counts = [-0.7, 8.5, -2.8, -5.0, -6.4]
magnitudes = []
for v in counts:
    if v < 0:
        magnitudes.append(-v)
    else:
        magnitudes.append(v)
print(magnitudes)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
