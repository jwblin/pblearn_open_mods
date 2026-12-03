---
id: intro_pfs_practice.numpy_1d_indexing30
type: code
title: Looping over tide-gauge readings in reverse
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A harbor authority records tide height (in meters) at `5` buoys, in order from
inner harbor to outer: `[1.2, 1.5, 1.8, 2.0, 2.3]`. Import `numpy` under its
conventional alias `np`. Assign `tide` the array built from that list. Using a
for loop, print the readings in reverse order, from outer to inner.

```starter
# your code here
```

```expected
2.3
2.0
1.8
1.5
1.2
```

```solution
import numpy as np

tide = np.array([1.2, 1.5, 1.8, 2.0, 2.3])
for i in range(len(tide) - 1, -1, -1):
    print(tide[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
