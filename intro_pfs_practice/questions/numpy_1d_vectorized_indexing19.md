---
id: intro_pfs_practice.numpy_1d_vectorized_indexing19
type: code
title: Selecting comfortable cabin pressures for a flight test
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An aerospace engineer records cabin pressure (in kPa) at `5` points
during a flight test: `[75, 81, 70, 85, 78]`. Import `numpy` under its
conventional alias `np`. Assign `cabin_pressure` the array built from
that list, then print only the readings within the comfortable range of
`76` to `84` kPa, inclusive of both ends.

```starter
# your code here
```

```expected
[81 78]
```

```solution
import numpy as np

cabin_pressure = np.array([75, 81, 70, 85, 78])
print(cabin_pressure[(cabin_pressure >= 76) & (cabin_pressure <= 84)])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
