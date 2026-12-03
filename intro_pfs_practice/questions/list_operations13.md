---
id: intro_pfs_practice.list_operations13
type: code
title: Building a list of trial measurements above a threshold
teaches: list_operations
requires: lists, for_loops_basic
---
A list of trial measurements, `[39.2, 5.0, 15.7, 25.3, 17.8, 23.0]`, needs filtering. Assign `trials` that list. Using a loop, build up `over_limit`, a new list containing just the values of `trials` greater than `25.8`, in order, starting from an empty list. Print `over_limit`.

```starter
# your code here
```

```expected
[39.2]
```

```tests
assert trials == [39.2, 5.0, 15.7, 25.3, 17.8, 23.0]
assert over_limit == [39.2]
```

```solution
trials = [39.2, 5.0, 15.7, 25.3, 17.8, 23.0]
over_limit = []
for v in trials:
    if v > 25.8:
        over_limit.append(v)
print(over_limit)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
