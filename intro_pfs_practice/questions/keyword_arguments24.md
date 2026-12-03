---
id: intro_pfs_practice.keyword_arguments24
type: code
title: Overriding a default by keyword in padded_margin
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `padded_margin` that takes one required parameter, `base`, and one parameter `margin` with a default value of `5`, and returns `base` plus `margin`. Call `padded_margin(18.1, margin=5.0)`, overriding the default, and print the result.

```starter
# your code here
```

```expected
23.1
```

```solution
def padded_margin(base, margin=5):
    return base + margin


print(padded_margin(18.1, margin=5.0))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
