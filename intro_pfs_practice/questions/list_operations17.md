---
id: intro_pfs_practice.list_operations17
type: code
title: Building a list of rainfall totals above a threshold
teaches: list_operations
requires: lists, for_loops_basic
---
A list of rainfall totals, `[16.4, 35.1, 30.1, 29.4, 23.4, 42.2]`, needs filtering. Assign `rainfall` that list. Using a loop, build up `over_limit`, a new list containing just the values of `rainfall` greater than `40.8`, in order, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
[42.2]
```

```tests
assert rainfall == [16.4, 35.1, 30.1, 29.4, 23.4, 42.2]
assert over_limit == [42.2]
```

```solution
rainfall = [16.4, 35.1, 30.1, 29.4, 23.4, 42.2]
over_limit = []
for v in rainfall:
    if v > 40.8:
        over_limit.append(v)
print(over_limit)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
