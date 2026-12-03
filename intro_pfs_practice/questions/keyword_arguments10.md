---
id: intro_pfs_practice.keyword_arguments10
type: code
title: Calling boosted_voltage and letting a default value apply
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `boosted_voltage` that takes one required parameter, `voltage`, and one parameter `boost` with a default value of `1`, and returns `voltage` times `boost`. Call `boosted_voltage(13.9)`, without specifying `boost`, and print the result.

```starter
# your code here
```

```expected
13.9
```

```solution
def boosted_voltage(voltage, boost=1):
    return voltage * boost


print(boosted_voltage(13.9))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
