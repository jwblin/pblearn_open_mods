---
id: intro_pfs_practice.numpy_1d_vectorized_ops16
type: code
title: Computing total mass from density and volume arrays
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A materials scientist records `3` samples' density (in $\text{g/cm}^3$): `[2.7,
7.9, 1.0]`, and their volume (in $\text{cm}^3$): `[10.0, 5.0, 20.0]`. Import
`numpy` under its conventional alias `np`. Assign `density` and `volume` the
arrays built from those lists. Compute the mass of each sample,

$$\text{mass} = \text{density} \times \text{volume}$$

applied to both arrays at once, with no explicit loop. Assign `mass` the result
and print it.

```starter
# your code here
```

```expected
[27.  39.5 20. ]
```

```solution
import numpy as np

density = np.array([2.7, 7.9, 1.0])
volume = np.array([10.0, 5.0, 20.0])
mass = density * volume
print(mass)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
