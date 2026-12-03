---
id: intro_pfs_practice.arithmetic3-10
type: code
title: Scaling a bacterial growth rate over several generations
teaches: arithmetic
requires: numeric_types
---

A bacterial growth rate of `4.0e-2` per hour is scaled by `5`
generations. Assign `rate` the value `4.0e-2` and `generations` the
value `5`. Assign `total_growth` by multiplying them, then print
`total_growth`.

```starter
# your code here
```

```expected
0.2
```

```tests
assert rate == 4.0e-2
assert generations == 5
assert total_growth == 0.2
```

```solution
rate = 4.0e-2
generations = 5
total_growth = rate * generations
print(total_growth)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
