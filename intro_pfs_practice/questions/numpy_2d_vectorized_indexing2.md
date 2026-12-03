---
id: intro_pfs_practice.numpy_2d_vectorized_indexing2
type: code
title: Selecting faint stars from a telescope survey grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An astronomer surveys `9` stars arranged in a `3`-row, `3`-column field,
recording apparent magnitude (larger means fainter): `[[2.1, 6.8, 4.5],
[7.9, 3.3, 5.0], [6.2, 2.8, 7.1]]`. Import `numpy` under its
conventional alias `np`. Assign `magnitude` the array built from that
nested list, then print only the entries above `6.0`.

```starter
# your code here
```

```expected
[6.8 7.9 6.2 7.1]
```

```solution
import numpy as np

magnitude = np.array([[2.1, 6.8, 4.5], [7.9, 3.3, 5.0], [6.2, 2.8, 7.1]])
print(magnitude[magnitude > 6.0])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
