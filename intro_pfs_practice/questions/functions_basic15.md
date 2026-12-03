---
id: intro_pfs_practice.functions_basic15
type: code
title: Defining a function that squares a reading
teaches: functions_basic
requires: variables
---
Define a function named `square_reading` that takes one parameter, `reading`, and returns `reading` squared. Call `square_reading(15.6)` and print the result.

```starter
# your code here
```

```expected
243.35999999999999
```

```solution
def square_reading(reading):
    return reading ** 2


print(square_reading(15.6))
```

```learn_more
For more information on basic functions, see Section 3.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
