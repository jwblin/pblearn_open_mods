---
id: intro_pfs_practice.arithmetic3-16
type: code
title: Scaling a radioactive decay constant across isotopes
teaches: arithmetic
requires: numeric_types
---

A decay constant of `1.5e-4` per year is scaled by a factor of `4`
representing four similar isotopes. Assign `decay_constant` the
value `1.5e-4` and `isotopes` the value `4`. Assign
`total_decay` by multiplying them, then print `total_decay`.

```starter
# your code here
```

```expected
0.0006
```

```tests
assert decay_constant == 1.5e-4
assert isotopes == 4
assert total_decay == 0.0006
```

```solution
decay_constant = 1.5e-4
isotopes = 4
total_decay = decay_constant * isotopes
print(total_decay)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
