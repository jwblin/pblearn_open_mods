---
id: intro_pfs_practice.conditionals_bool_ops23
type: code
title: Printing a status for a glacier survey with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A glacier survey's melt rate reads `50.7` mm/day (the limit is `62.1`) and its temperature reads `135.2` degrees Celsius (the limit is `117.4`). Assign `melt_rate` the value `50.7` and `temperature` the value `135.2`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert melt_rate == 50.7
assert temperature == 135.2
```

```solution
melt_rate = 50.7
temperature = 135.2
if melt_rate > 62.1 or temperature > 117.4:
    print("ALERT")
else:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
