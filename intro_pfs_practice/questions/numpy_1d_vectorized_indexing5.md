---
id: intro_pfs_practice.numpy_1d_vectorized_indexing5
type: code
title: Selecting low-salinity readings from a coastal survey
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An oceanographer records salinity (in parts per thousand) at `6`
stations along a coastal transect: `[34.5, 28.2, 33.8, 30.1, 35.0,
29.4]`. Import `numpy` under its conventional alias `np`. Assign
`salinity` the array built from that list, then print only the stations
below `30.0` ppt, indicating freshwater intrusion.

```starter
# your code here
```

```expected
[28.2 29.4]
```

```solution
import numpy as np

salinity = np.array([34.5, 28.2, 33.8, 30.1, 35.0, 29.4])
print(salinity[salinity < 30.0])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
