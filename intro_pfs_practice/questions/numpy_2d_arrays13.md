---
id: intro_pfs_practice.numpy_2d_arrays13
type: code
title: Creating a placeholder grid for antenna signal logs
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A radio-astronomy team plans to log a signal-strength reading for each of `5`
antennas across `2` observing runs, before any data has been collected: `5`
rows (one per antenna), `2` columns (one per run), all zero for now. Import
`numpy` under its conventional alias `np`. Assign `signal_log` an array holding
that grid of zeros, then print `signal_log`.

```starter
# your code here
```

```expected
[[0. 0.]
 [0. 0.]
 [0. 0.]
 [0. 0.]
 [0. 0.]]
```

```solution
import numpy as np

signal_log = np.zeros((5, 2))
print(signal_log)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
