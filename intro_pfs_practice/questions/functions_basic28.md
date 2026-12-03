---
id: intro_pfs_practice.functions_basic28
type: code
title: Defining a two-parameter function, net_force
teaches: functions_basic
requires: variables
---
Define a function named `net_force` that takes two parameters, `force` and `friction`, and returns `force` minus `friction`. Call `net_force(14.4, 11.6)` and print the result.

```starter
# your code here
```

```expected
2.8000000000000007
```

```solution
def net_force(force, friction):
    return force - friction


print(net_force(14.4, 11.6))
```

```learn_more
For more information on basic functions, see Section 3.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
