---
id: intro_pfs_practice.keyword_arguments17
type: code
title: Overriding a default by keyword in signal_gain
teaches: keyword_arguments
requires: positional_arguments
---
Define a function named `signal_gain` that takes one required parameter, `amplitude`, and one parameter `gain` with a default value of `2`, and returns `amplitude` times `gain`. Call `signal_gain(23.7, gain=6.3)`, overriding the default, and print the result.

```starter
# your code here
```

```expected
149.31
```

```solution
def signal_gain(amplitude, gain=2):
    return amplitude * gain


print(signal_gain(23.7, gain=6.3))
```

```learn_more
For more information on keyword arguments, see Section 5.2.1 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
