---
id: intro_pfs_practice.numpy_1d_indexing1
type: code
title: Accessing a single chemistry titration measurement
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A titration log records `5` pH readings: `[3.2, 5.6, 7.0, 9.1, 10.5]`. Import
`numpy` under its conventional alias `np`. Assign `ph_values` the array built
from that list, then print the third reading in the log.

```starter
# your code here
```

```expected
7.0
```

```solution
import numpy as np

ph_values = np.array([3.2, 5.6, 7.0, 9.1, 10.5])
print(ph_values[2])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
