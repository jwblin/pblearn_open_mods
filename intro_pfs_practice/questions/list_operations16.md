---
id: intro_pfs_practice.list_operations16
type: code
title: Building a list of absolute battery voltages
teaches: list_operations
requires: lists, for_loops_basic
---
A list of battery voltages, `[-9.2, 3.4, 5.3, 1.5, 7.5]`, mixes positive and negative values. Assign `voltages` that list. Using a loop, build up `magnitudes`, a new list where each negative value in `voltages` is replaced by its positive equivalent and each positive value is kept as-is, in order, starting from an empty list. Print `magnitudes`.

```starter
# your code here
```

```expected
[9.2, 3.4, 5.3, 1.5, 7.5]
```

```tests
assert voltages == [-9.2, 3.4, 5.3, 1.5, 7.5]
assert magnitudes == [9.2, 3.4, 5.3, 1.5, 7.5]
```

```solution
voltages = [-9.2, 3.4, 5.3, 1.5, 7.5]
magnitudes = []
for v in voltages:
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
