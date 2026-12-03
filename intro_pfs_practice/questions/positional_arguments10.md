---
id: intro_pfs_practice.positional_arguments10
type: code
title: Defining a function with two positional parameters, remaining_budget
teaches: positional_arguments
requires: functions_basic
---
Define a function named `remaining_budget` that takes two parameters, `total` and `spent`, in that order, and returns `total` minus `spent`. Call `remaining_budget(23, 11)` and print the result.

```starter
# your code here
```

```expected
12
```

```solution
def remaining_budget(total, spent):
    return total - spent


print(remaining_budget(23, 11))
```

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
