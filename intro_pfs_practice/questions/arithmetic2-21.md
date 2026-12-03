---
id: intro_pfs_practice.arithmetic2-21
type: code
title: Adjusting a baseline noise floor by a scaled correction
teaches: arithmetic
requires: numeric_types
---

A noise floor baseline of `-90` dBm is corrected by adding a
calibration offset of `3` times a gain factor of `2`. Assign
`baseline` the value `-90`, `offset` the value `3`, and `gain` the
value `2`. Assign `corrected` using one expression, then print
`corrected`.

```starter
# your code here
```

```expected
-84
```

```tests
assert baseline == -90
assert offset == 3
assert gain == 2
assert corrected == -84
```

```solution
baseline = -90
offset = 3
gain = 2
corrected = baseline + offset * gain
print(corrected)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
