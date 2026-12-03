---
id: intro_pfs_practice.conditionals_bool_ops8
type: code
title: Flagging a greenhouse as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A greenhouse's humidity reads `64.0` percent (the idle floor is `77.1`) and its temperature reads `129.1` degrees Celsius (the idle floor is `137.2`). Assign `humidity` the value `64.0` and `temperature` the value `129.1`. Using an `if` statement (no `else`), print `IDLE` only if *both* `humidity` and `temperature` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert humidity == 64.0
assert temperature == 129.1
```

```solution
humidity = 64.0
temperature = 129.1
if humidity < 77.1 and temperature < 137.2:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
