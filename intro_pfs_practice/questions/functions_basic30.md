---
id: intro_pfs_practice.functions_basic30
type: code
title: Defining a two-parameter function, average_two
teaches: functions_basic
requires: variables
---
Define a function named `average_two` that takes two parameters, `x` and `y`, and returns the average of `x` and `y`. Call `average_two(11.3, 17.8)` and print the result.

```starter
# your code here
```

```expected
14.55
```

```solution
def average_two(x, y):
    return (x + y) / 2


print(average_two(11.3, 17.8))
```

```learn_more
For more information on basic functions, see Section 3.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
