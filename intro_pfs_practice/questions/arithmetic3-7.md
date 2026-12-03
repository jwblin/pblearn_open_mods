---
id: intro_pfs_practice.arithmetic3-7
type: code
title: Scaling a dilution factor across samples
teaches: arithmetic
requires: numeric_types
---

A dilution factor of `4.0e-2` is applied to `6` samples. Assign
`dilution` the value `4.0e-2` and `samples` the value `6`. Assign
`total_dilution` by multiplying them, then print `total_dilution`.

```starter
# your code here
```

```expected
0.24
```

```tests
assert dilution == 4.0e-2
assert samples == 6
assert total_dilution == 0.24
```

```solution
dilution = 4.0e-2
samples = 6
total_dilution = dilution * samples
print(total_dilution)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
