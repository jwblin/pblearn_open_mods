---
id: intro_pfs_practice.functions_basic18
type: code
title: Defining a function that scales a voltage
teaches: functions_basic
requires: variables
---
Define a function named `double_voltage` that takes one parameter, `voltage`, and returns `voltage` multiplied by `2`. Call `double_voltage(3.1)` and print the result.

```starter
# your code here
```

```expected
6.2
```

```solution
def double_voltage(voltage):
    return voltage * 2


print(double_voltage(3.1))
```

```learn_more
For more information on basic functions, see Section 3.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
