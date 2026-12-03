---
id: intro_pfs_practice.conditionals_bool_ops18
type: code
title: Confirming a quarry is fully within limits
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A quarry's dust level reads `118.9` mg/m3 (the limit is `121.1`) and its noise level reads `135.3` dB (the limit is `149.6`). Assign `dust_level` the value `118.9` and `noise_level` the value `135.3`. Using an `if` statement (no `else`), print `OK` only if *both* `dust_level` and `noise_level` are within their own limits, combining the two comparisons with `and`.

```starter
# your code here
```

```expected
OK
```

```tests
assert dust_level == 118.9
assert noise_level == 135.3
```

```solution
dust_level = 118.9
noise_level = 135.3
if dust_level <= 121.1 and noise_level <= 149.6:
    print("OK")
```

```learn_more
For more information on branching statements, see Section 6.2.4,
and for more information on boolean expressions, see Section 8.2.2,
both in Lin et al. (2022), *An Introduction to Python Programming
for Scientists and Engineers.*
```
