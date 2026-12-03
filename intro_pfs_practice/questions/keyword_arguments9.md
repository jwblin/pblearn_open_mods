---
id: intro_pfs_practice.keyword_arguments9
type: code
title: Calling adjusted_temp and letting a default value apply
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `adjusted_temp` that takes one required parameter, `temp`, and one parameter `offset` with a default value of `0`, and returns `temp` plus `offset`. Call `adjusted_temp(6.6)`, without specifying `offset`, and print the result.

```starter
# your code here
```

```expected
6.6
```

```solution
def adjusted_temp(temp, offset=0):
    return temp + offset


print(adjusted_temp(6.6))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
