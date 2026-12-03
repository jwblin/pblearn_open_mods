---
id: intro_pfs_practice.keyword_arguments20
type: code
title: Overriding a default by keyword in adjusted_temp
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `adjusted_temp` that takes one required parameter, `temp`, and one parameter `offset` with a default value of `0`, and returns `temp` plus `offset`. Call `adjusted_temp(23.0, offset=4.3)`, overriding the default, and print the result.

```starter
# your code here
```

```expected
27.3
```

```solution
def adjusted_temp(temp, offset=0):
    return temp + offset


print(adjusted_temp(23.0, offset=4.3))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
