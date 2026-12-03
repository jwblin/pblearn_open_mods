---
id: intro_pfs_practice.list_operations9
type: code
title: Building a list of core depths above a threshold
teaches: list_operations
requires: lists, for_loops_basic
---
A list of core depths, `[6.8, 16.1, 41.0, 9.9, 29.5, 32.3]`, needs filtering. Assign `depths` that list. Using a loop, build up `over_limit`, a new list containing just the values of `depths` greater than `19.5`, in order, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
[41.0, 29.5, 32.3]
```

```tests
assert depths == [6.8, 16.1, 41.0, 9.9, 29.5, 32.3]
assert over_limit == [41.0, 29.5, 32.3]
```

```solution
depths = [6.8, 16.1, 41.0, 9.9, 29.5, 32.3]
over_limit = []
for v in depths:
    if v > 19.5:
        over_limit.append(v)
print(over_limit)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
