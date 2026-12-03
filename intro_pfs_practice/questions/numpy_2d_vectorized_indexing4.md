---
id: intro_pfs_practice.numpy_2d_vectorized_indexing4
type: code
title: Selecting febrile patients from a ward's temperature grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A nurse records the body temperature (in Celsius) of `9` patients
arranged in a `3`-row, `3`-column ward chart: `[[36.8, 38.5, 37.1],
[39.2, 36.5, 38.0], [37.4, 39.0, 36.9]]`. Import `numpy` under its
conventional alias `np`. Assign `body_temp` the array built from that
nested list, then print only the entries at or above `38.0`.

```starter
# your code here
```

```expected
[38.5 39.2 38.  39. ]
```

```solution
import numpy as np

body_temp = np.array([[36.8, 38.5, 37.1], [39.2, 36.5, 38.0], [37.4, 39.0, 36.9]])
print(body_temp[body_temp >= 38.0])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
