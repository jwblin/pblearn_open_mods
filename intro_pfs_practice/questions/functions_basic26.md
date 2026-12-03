---
id: intro_pfs_practice.functions_basic26
type: code
title: Defining a two-parameter function, average_two
teaches: functions_basic
requires: variables
---
Define a function named `average_two` that takes two parameters, `x` and `y`, and returns the average of `x` and `y`. Call `average_two(2.2, 16.4)` and print the result.

```starter
# your code here
```

```expected
9.299999999999999
```

```solution
def average_two(x, y):
    return (x + y) / 2


print(average_two(2.2, 16.4))
```

```learn_more
For more information on basic functions, see Section 3.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
