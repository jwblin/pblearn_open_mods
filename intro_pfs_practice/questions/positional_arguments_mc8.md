---
id: intro_pfs_practice.positional_arguments_mc8
type: mc
title: Predicting output when two positional arguments are swapped
teaches: positional_arguments
requires: functions_basic
choices:
  - 17, then -17
  - 17, then 17
  - -17, then -17
  - -17, then 17
answer: a
---
Consider this function, which takes two positional parameters, `a`, then `b`:

```
def subtract_vals(a, b):
    return a - b


print(subtract_vals(20, 3))
print(subtract_vals(3, 20))
```

What does this code print?

```learn_more
For more information on positional arguments, see Section 3.2.3
and 4.2.1 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
