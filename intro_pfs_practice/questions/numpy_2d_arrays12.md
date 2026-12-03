---
id: intro_pfs_practice.numpy_2d_arrays12
type: code
title: Creating a placeholder grid for borehole gas readings
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A mining engineer plans to log a gas-concentration reading for each of `3`
boreholes at each of `4` depths, before any sampling has begun: `3` rows (one
per borehole), `4` columns (one per depth), all zero for now. Import `numpy`
under its conventional alias `np`. Assign `gas_levels` an array holding that
grid of zeros, then print `gas_levels`.

```starter
# your code here
```

```expected
[[0. 0. 0. 0.]
 [0. 0. 0. 0.]
 [0. 0. 0. 0.]]
```

```solution
import numpy as np

gas_levels = np.zeros((3, 4))
print(gas_levels)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
