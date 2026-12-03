---
id: intro_pfs_practice.numpy_1d_vectorized_indexing8
type: code
title: Counting overdosed trial subjects
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A pharmacologist records the blood concentration (in mg/L) of a drug in
`6` trial subjects: `[2.1, 5.8, 3.4, 6.2, 4.0, 5.9]`. Import `numpy`
under its conventional alias `np`. Assign `concentration` the array
built from that list, then print how many subjects are above `5.0` mg/L,
with no explicit loop.

```starter
# your code here
```

```expected
3
```

```solution
import numpy as np

concentration = np.array([2.1, 5.8, 3.4, 6.2, 4.0, 5.9])
print((concentration > 5.0).sum())
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
