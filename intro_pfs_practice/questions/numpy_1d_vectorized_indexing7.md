---
id: intro_pfs_practice.numpy_1d_vectorized_indexing7
type: code
title: Selecting shallow quakes from a seismic catalog
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A seismologist records the depth (in km) of `6` earthquakes in a
regional catalog: `[12, 45, 8, 60, 15, 5]`. Import `numpy` under its
conventional alias `np`. Assign `depth` the array built from that list,
then print only the quakes shallower than `20` km.

```starter
# your code here
```

```expected
[12  8 15  5]
```

```solution
import numpy as np

depth = np.array([12, 45, 8, 60, 15, 5])
print(depth[depth < 20])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
