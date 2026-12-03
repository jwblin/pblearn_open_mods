---
id: intro_pfs_practice.numpy_2d_arrays14
type: code
title: Creating a placeholder grid for greenhouse humidity logs
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A greenhouse manager plans to log humidity for `2` zones across `6` hours of
the day, before any sensor data has come in: `2` rows (one per zone), `6`
columns (one per hour), all zero for now. Import `numpy` under its conventional
alias `np`. Assign `humidity_log` an array holding that grid of zeros, then
print `humidity_log`.

```starter
# your code here
```

```expected
[[0. 0. 0. 0. 0. 0.]
 [0. 0. 0. 0. 0. 0.]]
```

```solution
import numpy as np

humidity_log = np.zeros((2, 6))
print(humidity_log)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
