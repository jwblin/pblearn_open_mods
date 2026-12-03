---
id: intro_pfs_practice.numpy_2d_indexing3
type: code
title: Accessing a single dose-response reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A pharmacology study records drug concentration (in mg/L) for `3`
subjects across `4` time points, arranging readings one row per subject
and one column per time point: `[[2.1, 3.4, 2.8, 1.9], [3.0, 3.6, 3.1,
2.2], [1.8, 2.0, 2.4, 1.5]]`. Import `numpy` under its conventional
alias `np`. Assign `dose` the array built from that nested list, then
print the reading from the first row's fourth column.

```starter
# your code here
```

```expected
1.9
```

```solution
import numpy as np

dose = np.array([[2.1, 3.4, 2.8, 1.9], [3.0, 3.6, 3.1, 2.2], [1.8, 2.0, 2.4, 1.5]])
print(dose[0, 3])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
