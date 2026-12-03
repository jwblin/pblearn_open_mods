---
id: intro_pfs_practice.list_operations15
type: code
title: Building a list of squared soil sample indices
teaches: list_operations
requires: lists, for_loops_basic
---
A set of readings is numbered `4` through `7`. Using a loop, build up `squares`, a list containing the square of each number from `4` to `7` in order, one value at a time, starting from an empty list. Print `squares`.

```starter
# your code here
```

```expected
[16, 25, 36, 49]
```

```tests
assert squares == [16, 25, 36, 49]
```

```solution
squares = []
for n in range(4, 8):
    squares.append(n ** 2)
print(squares)
```

```learn_more
For more information on lists as objects and list methods, see
Section 9.2.3 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
