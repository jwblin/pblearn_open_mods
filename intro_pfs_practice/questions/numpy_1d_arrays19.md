---
id: intro_pfs_practice.numpy_1d_arrays19
type: code
title: Scheduling a grid of telescope exposure times
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic, keyword_arguments
---
An astronomer schedules `5` evenly spaced exposure times between `0` and `2`
seconds, including both endpoints. Import `numpy` under its conventional alias
`np`. Assign `exposure_grid` that array, passing the number of points as a
keyword argument. Print `exposure_grid`.

```starter
# your code here
```

```expected
[0.  0.5 1.  1.5 2. ]
```

```solution
import numpy as np

exposure_grid = np.linspace(0, 2, num=5)
print(exposure_grid)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
