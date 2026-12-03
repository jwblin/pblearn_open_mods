---
id: intro_pfs_practice.positional_arguments20
type: code
title: Defining a function with two positional parameters, height_diff
teaches: positional_arguments
requires: functions_basic
---
Define a function named `height_diff` that takes two parameters, `top` and `bottom`, in that order, and returns `top` minus `bottom`. Call `height_diff(60, 29)` and print the result.

```starter
# your code here
```

```expected
31
```

```solution
def height_diff(top, bottom):
    return top - bottom


print(height_diff(60, 29))
```

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
