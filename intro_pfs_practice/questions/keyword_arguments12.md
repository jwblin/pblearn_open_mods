---
id: intro_pfs_practice.keyword_arguments12
type: code
title: Calling scaled_reading and letting a default value apply
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `scaled_reading` that takes one required parameter, `value`, and one parameter `scale` with a default value of `1.5`, and returns `value` times `scale`. Call `scaled_reading(14.2)`, without specifying `scale`, and print the result.

```starter
# your code here
```

```expected
21.299999999999997
```

```solution
def scaled_reading(value, scale=1.5):
    return value * scale


print(scaled_reading(14.2))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
