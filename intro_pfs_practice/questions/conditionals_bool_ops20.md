---
id: intro_pfs_practice.conditionals_bool_ops20
type: code
title: Flagging a wastewater plant as fully idle
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A wastewater plant's ph reads `106.5` pH (the idle floor is `107.9`) and its turbidity reads `140.5` NTU (the idle floor is `150.3`). Assign `ph` the value `106.5` and `turbidity` the value `140.5`. Using an `if` statement (no `else`), print `IDLE` only if *both* `ph` and `turbidity` are below their own idle floors, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
IDLE
```

```tests
assert ph == 106.5
assert turbidity == 140.5
```

```solution
ph = 106.5
turbidity = 140.5
if ph < 107.9 and turbidity < 150.3:
    print("IDLE")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
