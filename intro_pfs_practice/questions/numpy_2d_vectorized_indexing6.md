---
id: intro_pfs_practice.numpy_2d_vectorized_indexing6
type: code
title: Selecting loud zones from a factory noise survey grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An acoustician measures sound level (in decibels) at `9` points on a
factory floor arranged in a `3`-row, `3`-column grid: `[[72, 95, 68],
[102, 80, 90], [75, 110, 85]]`. Import `numpy` under its conventional
alias `np`. Assign `decibels` the array built from that nested list,
then print only the entries above `90`.

```starter
# your code here
```

```expected
[ 95 102 110]
```

```solution
import numpy as np

decibels = np.array([[72, 95, 68], [102, 80, 90], [75, 110, 85]])
print(decibels[decibels > 90])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
