---
id: intro_pfs_practice.numpy_2d_vectorized_indexing3
type: code
title: Selecting undersized rivets from a quality-check tray
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A structural engineer measures the shank diameter (in mm) of `9` rivets
pulled from a batch, arranged in a `3`-row, `3`-column tray: `[[6.0,
5.4, 6.1], [5.2, 5.9, 6.0], [5.6, 6.2, 5.3]]`. Import `numpy` under its
conventional alias `np`. Assign `diameter` the array built from that
nested list, then print only the entries below `5.5`.

```starter
# your code here
```

```expected
[5.4 5.2 5.3]
```

```solution
import numpy as np

diameter = np.array([[6.0, 5.4, 6.1], [5.2, 5.9, 6.0], [5.6, 6.2, 5.3]])
print(diameter[diameter < 5.5])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
