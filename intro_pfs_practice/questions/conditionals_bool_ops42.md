---
id: intro_pfs_practice.conditionals_bool_ops42
type: code
title: Confirming a cold storage is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A cold storage's temperature reads `64.0` degrees Celsius (the limit is `75.1`) and its humidity reads `150.0` percent (the limit is `165.8`). Assign `temperature` the value `64.0` and `humidity` the value `150.0`. Using an `if` statement (no `else`), print `OK` only if *both* `temperature` and `humidity` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert temperature == 64.0
assert humidity == 150.0
```

```solution
temperature = 64.0
humidity = 150.0
if temperature <= 75.1 and humidity <= 165.8:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
