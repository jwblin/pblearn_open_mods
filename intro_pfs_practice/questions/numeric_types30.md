---
id: intro_pfs_practice.numeric_types30
type: code
title: Checking a well id and a flow rate
teaches: numeric_types
requires: variables
---

Assign `well_number` the value `4` and `flow_rate` the value `2.8`.
Print the type of `well_number`, then on its own line print the
type of `flow_rate`.

```starter
# your code here
```

```expected
<class 'int'>
<class 'float'>
```

```tests
assert well_number == 4 and isinstance(well_number, int)
assert flow_rate == 2.8 and isinstance(flow_rate, float)
```

```solution
well_number = 4
flow_rate = 2.8
print(type(well_number))
print(type(flow_rate))
```

```learn_more
For more information on the idea of typing, see Section 5.2.7 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
