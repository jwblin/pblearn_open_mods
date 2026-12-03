---
id: intro_pfs_practice.numpy_2d_vectorized_indexing20
type: code
title: Selecting out-of-range glucose readings from a weekly chart
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A clinician records a patient's blood glucose (in mg/dL) across `9`
checks arranged in a `3`-row, `3`-column weekly chart: `[[95, 140, 70],
[180, 105, 85], [125, 60, 150]]`. Import `numpy` under its conventional
alias `np`. Assign `glucose` the array built from that nested list, then
print only the entries that are out of range -- below `80` or above
`130`.

```starter
# your code here
```

```expected
[140  70 180  60 150]
```

```solution
import numpy as np

glucose = np.array([[95, 140, 70], [180, 105, 85], [125, 60, 150]])
print(glucose[(glucose < 80) | (glucose > 130)])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
