---
id: intro_pfs_practice.keyword_arguments28
type: code
title: Overriding two defaults, given in the opposite order, in alloy_strength
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `alloy_strength` that takes one required parameter, `base`, and two parameters with defaults, `temp_factor` (default `1.0`) and `age_factor` (default `1.0`), and returns `base` times `temp_factor` times `age_factor`. Call `alloy_strength(77.6, age_factor=1.73, temp_factor=1.36)`, giving the two keyword arguments in the opposite order from the function's own definition, and print the result.

```starter
# your code here
```

```expected
182.57728
```

```solution
def alloy_strength(base, temp_factor=1.0, age_factor=1.0):
    return base * temp_factor * age_factor


print(alloy_strength(77.6, age_factor=1.73, temp_factor=1.36))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
