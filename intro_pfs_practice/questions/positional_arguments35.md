---
id: intro_pfs_practice.positional_arguments35
type: code
title: Defining a three-parameter function, mix
teaches: positional_arguments
requires: functions_basic
---
Define a function named `mix` that takes three parameters, `a`, `b`, then `c`, in that order, and returns `a` minus `b` plus `c`. Call `mix(14, 8, 7)` and print the result.

```starter
# your code here
```

```expected
13
```

```solution
def mix(a, b, c):
    return a - b + c


print(mix(14, 8, 7))
```

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
