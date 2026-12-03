---
id: intro_pfs_practice.numpy_1d_vectorized_indexing6
type: code
title: Selecting loud intervals from a noise survey
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An acoustician records the sound level (in decibels) at `5` moments
during a factory shift: `[72, 95, 68, 102, 80]`. Import `numpy` under
its conventional alias `np`. Assign `decibels` the array built from that
list, then print only the readings above `90` decibels, which require
hearing protection.

```starter
# your code here
```

```expected
[ 95 102]
```

```solution
import numpy as np

decibels = np.array([72, 95, 68, 102, 80])
print(decibels[decibels > 90])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
