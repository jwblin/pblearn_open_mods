---
id: intro_pfs_practice.positional_arguments6
type: code
title: Defining a function with two positional parameters, pressure_diff
teaches: positional_arguments
requires: functions_basic
---
Define a function named `pressure_diff` that takes two parameters, `high` and `low`, in that order, and returns `high` minus `low`. Call `pressure_diff(28, 20)` and print the result.

```starter
# your code here
```

```expected
8
```

```solution
def pressure_diff(high, low):
    return high - low


print(pressure_diff(28, 20))
```

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
