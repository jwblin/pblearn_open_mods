---
id: intro_pfs_practice.positional_arguments36
type: code
title: Defining a three-parameter function, blend
teaches: positional_arguments
requires: functions_basic
---
Define a function named `blend` that takes three parameters, `x`, `y`, then `z`, in that order, and returns `x` minus `y` plus `z`. Call `blend(14, 3, 8)` and print the result.

```starter
# your code here
```

```expected
19
```

```solution
def blend(x, y, z):
    return x - y + z


print(blend(14, 3, 8))
```

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
