---
id: intro_pfs_practice.numpy_1d_vectorized_ops20
type: code
title: Computing kinetic energy from mass and velocity arrays
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A mechanical engineer records `3` carts' mass (in kg): `[2.0, 4.0, 1.0]`, and
velocity (in m/s): `[3.0, 2.0, 6.0]`. Import `numpy` under its conventional
alias `np`. Assign `mass` and `velocity` the arrays built from those lists.
Compute the kinetic energy of each cart,

$$\text{ke} = 0.5 \times \text{mass} \times \text{velocity}^2$$

applied to both arrays at once, with no explicit loop. Assign `ke` the result
and print it.

```starter
# your code here
```

```expected
[ 9.  8. 18.]
```

```solution
import numpy as np

mass = np.array([2.0, 4.0, 1.0])
velocity = np.array([3.0, 2.0, 6.0])
ke = 0.5 * mass * velocity ** 2
print(ke)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
