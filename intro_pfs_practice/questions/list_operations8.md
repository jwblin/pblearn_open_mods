---
id: intro_pfs_practice.list_operations8
type: code
title: Building a list of absolute pH readings
teaches: list_operations
requires: lists, for_loops_basic
---
A list of pH readings, `[9.5, -9.1, 7.2, -4.2, -7.1]`, mixes positive and negative values. Assign `ph` that list. Using a loop, build up `magnitudes`, a new list where each negative value in `ph` is replaced by its positive equivalent and each positive value is kept as-is, in order, starting from an empty list. Print `magnitudes`.

```starter
# your code here
```

```expected
[9.5, 9.1, 7.2, 4.2, 7.1]
```

```tests
assert ph == [9.5, -9.1, 7.2, -4.2, -7.1]
assert magnitudes == [9.5, 9.1, 7.2, 4.2, 7.1]
```

```solution
ph = [9.5, -9.1, 7.2, -4.2, -7.1]
magnitudes = []
for v in ph:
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
