---
id: intro_pfs_practice.numpy_1d_indexing4
type: code
title: Accessing a single forest fire-risk index value
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A forester records a daily fire-risk index over `6` days: `[2.0, 3.5, 5.0, 7.5,
6.0, 4.0]`. Import `numpy` under its conventional alias `np`. Assign
`risk_index` the array built from that list, then print the fifth day's index.

```starter
# your code here
```

```expected
6.0
```

```solution
import numpy as np

risk_index = np.array([2.0, 3.5, 5.0, 7.5, 6.0, 4.0])
print(risk_index[4])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
