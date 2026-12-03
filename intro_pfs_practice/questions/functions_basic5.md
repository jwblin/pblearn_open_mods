---
id: intro_pfs_practice.functions_basic5
type: code
title: Defining a function with no parameters returning standard atmospheric pressure
teaches: functions_basic
requires: variables
---
A lab uses a fixed constant, standard atmospheric pressure, `101.325` kPa. Define a function named `atm_pressure` that takes no parameters and returns `101.325`. Call it and print the result.

```starter
# your code here
```

```expected
101.325
```

```solution
def atm_pressure():
    return 101.325


print(atm_pressure())
```

```learn_more
For more information on basic functions, see Section 3.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
