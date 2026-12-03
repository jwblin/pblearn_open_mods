---
id: intro_pfs_practice.conditionals_bool_ops28
type: code
title: Flagging a furnace as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A furnace's temperature reads `86.3` degrees Celsius (the idle floor is `105.4`) and its oxygen level reads `120.9` percent (the idle floor is `135.0`). Assign `temperature` the value `86.3` and `oxygen_level` the value `120.9`. Using an `if` statement (no `else`), print `IDLE` only if *both* `temperature` and `oxygen_level` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert temperature == 86.3
assert oxygen_level == 120.9
```

```solution
temperature = 86.3
oxygen_level = 120.9
if temperature < 105.4 and oxygen_level < 135.0:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
