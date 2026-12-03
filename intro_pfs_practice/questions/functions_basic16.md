---
id: intro_pfs_practice.functions_basic16
type: code
title: Defining a function that adds an offset to a celsius
teaches: functions_basic
requires: variables
---
Define a function named `to_kelvin` that takes one parameter, `celsius`, and returns `celsius` plus `273.15`. Call `to_kelvin(14.4)` and print the result.

```starter
# your code here
```

```expected
287.54999999999995
```

```solution
def to_kelvin(celsius):
    return celsius + 273.15


print(to_kelvin(14.4))
```

```learn_more
For more information on basic functions, see Section 3.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
