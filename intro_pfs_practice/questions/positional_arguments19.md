---
id: intro_pfs_practice.positional_arguments19
type: code
title: Defining a function with two positional parameters, net_force
teaches: positional_arguments
requires: functions_basic
---
Define a function named `net_force` that takes two parameters, `applied` and `friction`, in that order, and returns `applied` minus `friction`. Call `net_force(64, 49)` and print the result.

```starter
# your code here
```

```expected
15
```

```solution
def net_force(applied, friction):
    return applied - friction


print(net_force(64, 49))
```

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
