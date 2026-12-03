---
id: intro_pfs_practice.numpy_1d_indexing11
type: code
title: Selecting the middle readings from an air-quality log
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
An air-quality monitor records `5` PM2.5 readings (in $\mu\text{g/m}^3$):
`[12.0, 18.5, 25.0, 15.2, 10.8]`. Import `numpy` under its conventional alias
`np`. Assign `pm25` the array built from that list, then print just the middle
`3` readings -- leaving out the first and last.

```starter
# your code here
```

```expected
[18.5 25.  15.2]
```

```solution
import numpy as np

pm25 = np.array([12.0, 18.5, 25.0, 15.2, 10.8])
print(pm25[1:4])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
