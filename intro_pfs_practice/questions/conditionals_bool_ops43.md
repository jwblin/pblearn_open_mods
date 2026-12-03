---
id: intro_pfs_practice.conditionals_bool_ops43
type: code
title: Printing a status for a quarry with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A quarry's dust level reads `83.0` mg/m3 (the limit is `99.4`) and its noise level reads `103.2` dB (the limit is `83.5`). Assign `dust_level` the value `83.0` and `noise_level` the value `103.2`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert dust_level == 83.0
assert noise_level == 103.2
```

```solution
dust_level = 83.0
noise_level = 103.2
if dust_level > 99.4 or noise_level > 83.5:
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
