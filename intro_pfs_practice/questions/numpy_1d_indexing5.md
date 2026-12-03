---
id: intro_pfs_practice.numpy_1d_indexing5
type: code
title: Accessing a single vehicle-crash-test deceleration value
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
An automotive engineer records deceleration (in g) at `5` points during a crash
test: `[0.5, 2.1, 8.4, 12.0, 3.2]`. Import `numpy` under its conventional alias
`np`. Assign `deceleration` the array built from that list, then print the
third point's deceleration.

```starter
# your code here
```

```expected
8.4
```

```solution
import numpy as np

deceleration = np.array([0.5, 2.1, 8.4, 12.0, 3.2])
print(deceleration[2])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
