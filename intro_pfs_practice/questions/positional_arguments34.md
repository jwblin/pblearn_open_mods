---
id: intro_pfs_practice.positional_arguments34
type: code
title: Defining a three-parameter function, combine_forces
teaches: positional_arguments
requires: functions_basic
---
Define a function named `combine_forces` that takes three parameters, `f1`, `f2`, then `f3`, in that order, and returns `f1` minus `f2` plus `f3`. Call `combine_forces(13, 3, 8)` and print the result.

```starter
# your code here
```

```expected
18
```

```solution
def combine_forces(f1, f2, f3):
    return f1 - f2 + f3


print(combine_forces(13, 3, 8))
```

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
