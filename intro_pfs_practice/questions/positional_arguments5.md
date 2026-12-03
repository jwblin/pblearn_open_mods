---
id: intro_pfs_practice.positional_arguments5
type: code
title: Defining a function with two positional parameters, temp_drop
teaches: positional_arguments
requires: functions_basic
---
Define a function named `temp_drop` that takes two parameters, `start` and `end`, in that order, and returns `start` minus `end`. Call `temp_drop(77, 38)` and print the result.

```starter
# your code here
```

```expected
39
```

```solution
def temp_drop(start, end):
    return start - end


print(temp_drop(77, 38))
```

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
