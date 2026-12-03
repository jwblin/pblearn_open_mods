---
id: intro_pfs_practice.positional_arguments_mc3
type: mc
title: Predicting output when two positional arguments are swapped
teaches: positional_arguments
requires: functions_basic
choices:
  - 11, then -11
  - 11, then 11
  - -11, then -11
  - -11, then 11
answer: a
---
Consider this function, which takes two positional parameters, `a`, then `b`:

```
def subtract_vals(a, b):
    return a - b


print(subtract_vals(13, 2))
print(subtract_vals(2, 13))
```

What does this code print?

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
