---
id: intro_pfs_practice.conditionals_bool_ops16
type: code
title: Flagging a incubator as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A incubator's temperature reads `167.1` degrees Celsius (the idle floor is `181.3`) and its humidity reads `84.8` percent (the idle floor is `97.1`). Assign `temperature` the value `167.1` and `humidity` the value `84.8`. Using an `if` statement (no `else`), print `IDLE` only if *both* `temperature` and `humidity` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert temperature == 167.1
assert humidity == 84.8
```

```solution
temperature = 167.1
humidity = 84.8
if temperature < 181.3 and humidity < 97.1:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
