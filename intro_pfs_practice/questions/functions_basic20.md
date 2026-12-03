---
id: intro_pfs_practice.functions_basic20
type: code
title: Defining a function that adds an offset to a mass
teaches: functions_basic
requires: variables
---
Define a function named `add_tare` that takes one parameter, `mass`, and returns `mass` plus `5`. Call `add_tare(8.3)` and print the result.

```starter
# your code here
```

```expected
13.3
```

```solution
def add_tare(mass):
    return mass + 5


print(add_tare(8.3))
```

```learn_more
For more information on basic functions, see Section 3.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
