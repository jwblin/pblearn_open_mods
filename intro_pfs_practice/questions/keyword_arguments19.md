---
id: intro_pfs_practice.keyword_arguments19
type: code
title: Overriding a default by keyword in padded_margin
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `padded_margin` that takes one required parameter, `base`, and one parameter `margin` with a default value of `5`, and returns `base` plus `margin`. Call `padded_margin(29.2, margin=4.3)`, overriding the default, and print the result.

```starter
# your code here
```

```expected
33.5
```

```solution
def padded_margin(base, margin=5):
    return base + margin


print(padded_margin(29.2, margin=4.3))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
