---
id: intro_pfs_practice.numpy_1d_vectorized_indexing2
type: code
title: Selecting faint stars from a telescope survey
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An astronomer records the apparent magnitude of `5` stars in a survey
field: `[2.1, 6.8, 4.5, 7.9, 3.3]` (a larger magnitude means a fainter
star). Import `numpy` under its conventional alias `np`. Assign
`magnitude` the array built from that list, then print only the stars
fainter than magnitude `6.0`.

```starter
# your code here
```

```expected
[6.8 7.9]
```

```solution
import numpy as np

magnitude = np.array([2.1, 6.8, 4.5, 7.9, 3.3])
print(magnitude[magnitude > 6.0])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
