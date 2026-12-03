---
id: intro_pfs_practice.numpy_2d_vectorized_indexing19
type: code
title: Selecting viable incubation temperatures from a log grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A microbiologist records incubator temperature (in Celsius) across `9`
checks arranged in a `3`-row, `3`-column log grid: `[[35, 39, 30], [37,
42, 36], [38, 33, 40]]`. Import `numpy` under its conventional alias
`np`. Assign `incubator_temp` the array built from that nested list,
then print only the entries that fall within the range of `35` to `39`,
inclusive of both ends.

```starter
# your code here
```

```expected
[35 39 37 36 38]
```

```solution
import numpy as np

incubator_temp = np.array([[35, 39, 30], [37, 42, 36], [38, 33, 40]])
print(incubator_temp[(incubator_temp >= 35) & (incubator_temp <= 39)])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
