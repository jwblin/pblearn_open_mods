---
id: intro_pfs_practice.arithmetic3-9
type: code
title: Splitting a charge across capacitor cells
teaches: arithmetic
requires: numeric_types
---

A stored charge of `6.0e-3` coulombs is split evenly across `3`
capacitor cells. Assign `charge` the value `6.0e-3` and `cells` the
value `3`. Assign `charge_per_cell` by dividing, then print
`charge_per_cell`.

```starter
# your code here
```

```expected
0.002
```

```tests
assert charge == 6.0e-3
assert cells == 3
assert charge_per_cell == 0.002
```

```solution
charge = 6.0e-3
cells = 3
charge_per_cell = charge / cells
print(charge_per_cell)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
