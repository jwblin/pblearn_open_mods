---
id: intro_pfs_practice.numpy_1d_indexing14
type: code
title: Selecting the middle few blood-oxygen readings
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A pulse oximeter records `6` blood-oxygen readings (as a percentage): `[97, 96,
95, 94, 96, 98]`. Import `numpy` under its conventional alias `np`. Assign
`spo2` the array built from that list, then print just the middle `4` readings
-- leaving out the first and last.

```starter
# your code here
```

```expected
[96 95 94 96]
```

```solution
import numpy as np

spo2 = np.array([97, 96, 95, 94, 96, 98])
print(spo2[1:5])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
