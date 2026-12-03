---
id: intro_pfs_practice.keyword_arguments21
type: code
title: Overriding a default by keyword in boosted_voltage
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `boosted_voltage` that takes one required parameter, `voltage`, and one parameter `boost` with a default value of `1`, and returns `voltage` times `boost`. Call `boosted_voltage(17.6, boost=6.9)`, overriding the default, and print the result.

```starter
# your code here
```

```expected
121.44000000000001
```

```solution
def boosted_voltage(voltage, boost=1):
    return voltage * boost


print(boosted_voltage(17.6, boost=6.9))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
