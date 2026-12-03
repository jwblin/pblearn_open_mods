---
id: intro_pfs_practice.numpy_2d_vectorized_ops9
type: code
title: Computing joint compression stress across a sensor grid
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A structural engineer records force (in kN) on `2` joints across `3` load
cases: `[[40.0, 60.0, 80.0], [30.0, 45.0, 60.0]]`, and each joint's
cross-sectional area (in $\text{cm}^2$) at each load case: `[[20.0, 20.0,
20.0], [15.0, 15.0, 15.0]]`. Import `numpy` under its conventional alias `np`.
Assign `force` and `area` the arrays built from those nested lists. Compute the
stress at every position,

$$\text{stress} = \frac{\text{force}}{\text{area}}$$

applied to both arrays at once, with no explicit loop. Assign `stress` the
result and print it.

```starter
# your code here
```

```expected
[[2. 3. 4.]
 [2. 3. 4.]]
```

```solution
import numpy as np

force = np.array([[40.0, 60.0, 80.0], [30.0, 45.0, 60.0]])
area = np.array([[20.0, 20.0, 20.0], [15.0, 15.0, 15.0]])
stress = force / area
print(stress)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
