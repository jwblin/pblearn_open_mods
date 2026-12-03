---
id: intro_pfs_practice.numpy_1d_indexing8
type: code
title: Accessing the most recently logged greenhouse CO2 level
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A greenhouse monitor logs CO2 concentration (in ppm) every hour, in order:
`[420, 435, 410, 445, 430]`. Import `numpy` under its conventional alias `np`.
Assign `co2_levels` the array built from that list, then print the most
recently logged level, without counting how many there are.

```starter
# your code here
```

```expected
430
```

```solution
import numpy as np

co2_levels = np.array([420, 435, 410, 445, 430])
print(co2_levels[-1])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
