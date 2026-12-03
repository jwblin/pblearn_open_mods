---
id: intro_pfs_practice.numpy_1d_vectorized_indexing24
type: code
title: Selecting extreme tide heights from a harbor log
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An oceanographer records tide height (in meters) at a harbor over `6`
readings: `[1.2, 3.8, 0.4, 4.1, 2.0, 0.2]`. Import `numpy` under its
conventional alias `np`. Assign `tide_height` the array built from that
list, then print only the readings that are extreme -- below `0.5` or
above `3.5` meters.

```starter
# your code here
```

```expected
[3.8 0.4 4.1 0.2]
```

```solution
import numpy as np

tide_height = np.array([1.2, 3.8, 0.4, 4.1, 2.0, 0.2])
print(tide_height[(tide_height < 0.5) | (tide_height > 3.5)])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
