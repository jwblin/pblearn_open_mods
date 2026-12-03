---
id: intro_pfs_practice.keyword_arguments13
type: code
title: Overriding a default by keyword in scaled_reading
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `scaled_reading` that takes one required parameter, `value`, and one parameter `scale` with a default value of `1.5`, and returns `value` times `scale`. Call `scaled_reading(1.7, scale=1.8)`, overriding the default, and print the result.

```starter
# your code here
```

```expected
3.06
```

```solution
def scaled_reading(value, scale=1.5):
    return value * scale


print(scaled_reading(1.7, scale=1.8))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
