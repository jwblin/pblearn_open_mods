---
id: intro_pfs_practice.conditionals_bool_ops39
type: code
title: Printing a status for a seismic station with an if/else
teaches: conditionals_bool_ops
requires: booleans_operators, conditionals
---
A seismic station's amplitude reads `42.5` mm (the limit is `53.5`) and its frequency reads `196.4` Hz (the limit is `192.6`). Assign `amplitude` the value `42.5` and `frequency` the value `196.4`. Using `if`/`else`, print `ALERT` if either exceeds its own limit (combine with `or`); otherwise print `OK`.

```starter
# your code here
```

```expected
ALERT
```

```tests
assert amplitude == 42.5
assert frequency == 196.4
```

```solution
amplitude = 42.5
frequency = 196.4
if amplitude > 53.5 or frequency > 192.6:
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
