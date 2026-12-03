---
id: intro_pfs_practice.numpy_2d_vectorized_ops20
type: code
title: Totaling patient medication doses across a treatment week
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A nurse records medication doses (in mg) given to `2` patients over `4` days,
arranged one row per patient and one column per day: `[[50, 50, 25, 25], [100,
75, 75, 50]]`. Import `numpy` under its conventional alias `np`. Assign `doses`
the array built from that nested list. Compute the total dose received by each
patient, added up across every day, with no explicit loop. Assign
`patient_totals` the result and print it.

```starter
# your code here
```

```expected
[150 300]
```

```solution
import numpy as np

doses = np.array([[50, 50, 25, 25], [100, 75, 75, 50]])
patient_totals = doses.sum(axis=1)
print(patient_totals)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
