---
id: intro_pfs_practice.arithmetic1-14
type: code
title: Removing a spilled reagent volume
teaches: arithmetic
requires: numeric_types
---

A beaker starts with `250` mL of reagent, but `35` mL spilled during
transfer. Assign `starting_volume` the value `250` and `spilled` the
value `35`. Using the subtraction operator, assign `remaining` the
volume left, then print `remaining`.

```starter
# your code here
```

```expected
215
```

```tests
assert starting_volume == 250
assert spilled == 35
assert remaining == 215
```

```solution
starting_volume = 250
spilled = 35
remaining = starting_volume - spilled
print(remaining)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
