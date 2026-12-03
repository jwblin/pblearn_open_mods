---
id: intro_pfs_practice.numpy_1d_vectorized_indexing30
type: code
title: Reading a single element of a boolean mask of anomalies
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A seismograph logs four peak ground accelerations (in g). Import `numpy`
under its conventional alias `np`. Assign `accel` the array
`np.array([0.05, 0.22, 0.09, 0.31])`. Assign `mask` the result of `accel
> 0.2`. Print `mask[2]`.

```starter
# your code here
```

```expected
False
```

```solution
import numpy as np

accel = np.array([0.05, 0.22, 0.09, 0.31])
mask = accel > 0.2
print(mask[2])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
