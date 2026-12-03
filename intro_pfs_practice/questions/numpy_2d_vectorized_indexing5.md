---
id: intro_pfs_practice.numpy_2d_vectorized_indexing5
type: code
title: Selecting low-salinity readings from a coastal survey grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An oceanographer measures salinity (in parts per thousand) at `9`
stations arranged in a `3`-row, `3`-column coastal grid: `[[34.5, 28.2,
33.8], [30.1, 35.0, 29.4], [31.5, 27.8, 32.0]]`. Import `numpy` under
its conventional alias `np`. Assign `salinity` the array built from that
nested list, then print only the entries below `30.0`.

```starter
# your code here
```

```expected
[28.2 29.4 27.8]
```

```solution
import numpy as np

salinity = np.array([[34.5, 28.2, 33.8], [30.1, 35.0, 29.4], [31.5, 27.8, 32.0]])
print(salinity[salinity < 30.0])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
