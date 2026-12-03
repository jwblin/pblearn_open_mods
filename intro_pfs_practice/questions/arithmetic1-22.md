---
id: intro_pfs_practice.arithmetic1-22
type: code
title: Driving a conveyor through a pulley reduction
teaches: arithmetic
requires: numeric_types
---

A conveyor motor spins at `1800` RPM and drives a pulley with a
reduction ratio of `4`. Assign `motor_rpm` the value `1800` and
`ratio` the value `4`. Using floor division, assign `output_rpm` the
conveyor's speed, then print `output_rpm`.

```starter
# your code here
```

```expected
450
```

```tests
assert motor_rpm == 1800
assert ratio == 4
assert output_rpm == 450
```

```solution
motor_rpm = 1800
ratio = 4
output_rpm = motor_rpm // ratio
print(output_rpm)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
