---
id: intro_pfs_practice.numpy_1d_vectorized_indexing23
type: code
title: Selecting out-of-range blood glucose readings
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A clinician records blood glucose (in mg/dL) for a patient over `5`
checks: `[95, 140, 70, 180, 105]`. Import `numpy` under its conventional
alias `np`. Assign `glucose` the array built from that list, then print
only the readings that are out of the normal range -- below `80` or
above `130`.

```starter
# your code here
```

```expected
[140  70 180]
```

```solution
import numpy as np

glucose = np.array([95, 140, 70, 180, 105])
print(glucose[(glucose < 80) | (glucose > 130)])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
