---
id: intro_pfs_practice.keyword_arguments30
type: code
title: Overriding two defaults, given in the opposite order, in signal_quality
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `signal_quality` that takes one required parameter, `base`, and two parameters with defaults, `temp_factor` (default `1.0`) and `age_factor` (default `1.0`), and returns `base` times `temp_factor` times `age_factor`. Call `signal_quality(80.5, age_factor=1.32, temp_factor=1.67)`, giving the two keyword arguments in the opposite order from the function's own definition, and print the result.

```starter
# your code here
```

```expected
177.45420000000001
```

```solution
def signal_quality(base, temp_factor=1.0, age_factor=1.0):
    return base * temp_factor * age_factor


print(signal_quality(80.5, age_factor=1.32, temp_factor=1.67))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
