---
id: intro_pfs_practice.numpy_1d_vectorized_ops17
type: code
title: Computing muscle force from pressure and area arrays
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A biomechanics lab records `3` tendons' cross-sectional area (in
$\text{mm}^2$): `[20.0, 15.0, 25.0]`, and the stress applied (in MPa): `[5.0,
8.0, 4.0]`. Import `numpy` under its conventional alias `np`. Assign `area` and
`stress` the arrays built from those lists. Compute the force on each tendon,

$$\text{force} = \text{stress} \times \text{area}$$

applied to both arrays at once, with no explicit loop. Assign `force` the
result and print it.

```starter
# your code here
```

```expected
[100. 120. 100.]
```

```solution
import numpy as np

area = np.array([20.0, 15.0, 25.0])
stress = np.array([5.0, 8.0, 4.0])
force = stress * area
print(force)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
