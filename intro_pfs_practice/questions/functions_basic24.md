---
id: intro_pfs_practice.functions_basic24
type: code
title: Defining a two-parameter function, net_force
teaches: functions_basic
requires: variables
---
Define a function named `net_force` that takes two parameters, `force` and `friction`, and returns `force` minus `friction`. Call `net_force(17.1, 19.0)` and print the result.

```starter
# your code here
```

```expected
-1.8999999999999986
```

```solution
def net_force(force, friction):
    return force - friction


print(net_force(17.1, 19.0))
```

```learn_more
For more information on basic functions, see Section 3.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
