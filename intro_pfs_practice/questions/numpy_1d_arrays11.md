---
id: intro_pfs_practice.numpy_1d_arrays11
type: code
title: Starting a pollution index at baseline
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
An environmental monitoring network tracks a pollution index at `6` stations,
each starting at a neutral baseline before any correction is applied. Import
`numpy` under its conventional alias `np`. Assign `baseline_index` an array
holding that baseline value for each of the `6` stations, then print
`baseline_index`.

```starter
# your code here
```

```expected
[1. 1. 1. 1. 1. 1.]
```

```solution
import numpy as np

baseline_index = np.ones(6)
print(baseline_index)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
