---
id: intro_pfs_practice.numpy_1d_vectorized_indexing4
type: code
title: Selecting febrile patients from a ward's temperature log
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A nurse records the body temperature (in Celsius) of `5` patients on a
ward: `[36.8, 38.5, 37.1, 39.2, 36.5]`. Import `numpy` under its
conventional alias `np`. Assign `body_temp` the array built from that
list, then print only the patients at or above `38.0` degrees,
considered febrile.

```starter
# your code here
```

```expected
[38.5 39.2]
```

```solution
import numpy as np

body_temp = np.array([36.8, 38.5, 37.1, 39.2, 36.5])
print(body_temp[body_temp >= 38.0])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
