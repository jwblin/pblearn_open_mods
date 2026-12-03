---
id: intro_pfs_practice.numpy_1d_vectorized_ops28
type: code
title: Combining dead load and live load on a bridge span
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A civil engineer records `4` bridge spans' dead load (in kN): `[500.0, 650.0,
480.0, 720.0]`, and live load: `[200.0, 300.0, 150.0, 350.0]`. Import `numpy`
under its conventional alias `np`. Assign `dead_load` and `live_load` the
arrays built from those lists. Compute the total load on each span,

$$\text{total\_load} = \text{dead\_load} + \text{live\_load}$$

applied to both arrays at once, with no explicit loop. Assign `total_load` the
result and print it.

```starter
# your code here
```

```expected
[ 700.  950.  630. 1070.]
```

```solution
import numpy as np

dead_load = np.array([500.0, 650.0, 480.0, 720.0])
live_load = np.array([200.0, 300.0, 150.0, 350.0])
total_load = dead_load + live_load
print(total_load)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
