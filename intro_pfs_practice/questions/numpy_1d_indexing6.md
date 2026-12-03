---
id: intro_pfs_practice.numpy_1d_indexing6
type: code
title: Accessing the most recent glucose reading
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A continuous glucose monitor records `5` readings (in mg/dL), in the order
taken: `[95, 110, 102, 98, 105]`. Import `numpy` under its conventional alias
`np`. Assign `glucose` the array built from that list, then print the most
recently recorded reading, without counting how many readings there are.

```starter
# your code here
```

```expected
105
```

```solution
import numpy as np

glucose = np.array([95, 110, 102, 98, 105])
print(glucose[-1])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
