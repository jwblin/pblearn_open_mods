---
id: intro_pfs_practice.numpy_2d_vectorized_indexing21
type: code
title: Selecting extreme tide heights from a harbor log grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An oceanographer records tide height (in meters) at `9` moments arranged
in a `3`-row, `3`-column harbor log grid: `[[1.2, 3.8, 0.4], [4.1, 2.0,
0.2], [1.8, 3.6, 2.5]]`. Import `numpy` under its conventional alias
`np`. Assign `tide_height` the array built from that nested list, then
print only the entries that are out of range -- below `0.5` or above
`3.5`.

```starter
# your code here
```

```expected
[3.8 0.4 4.1 0.2 3.6]
```

```solution
import numpy as np

tide_height = np.array([[1.2, 3.8, 0.4], [4.1, 2.0, 0.2], [1.8, 3.6, 2.5]])
print(tide_height[(tide_height < 0.5) | (tide_height > 3.5)])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
