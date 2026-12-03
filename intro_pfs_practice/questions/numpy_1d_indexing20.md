---
id: intro_pfs_practice.numpy_1d_indexing20
type: code
title: Looping over ice-core samples with their position
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A glaciologist records `5` ice-core dust concentrations (in ppm): `[12.0, 15.5,
10.0, 18.0, 14.5]`. Import `numpy` under its conventional alias `np`. Assign
`dust` the array built from that list. Using a for loop, print each reading
alongside its position in the core, starting the count at `0`, with the
position and the reading separated by a space.

```starter
# your code here
```

```expected
0 12.0
1 15.5
2 10.0
3 18.0
4 14.5
```

```solution
import numpy as np

dust = np.array([12.0, 15.5, 10.0, 18.0, 14.5])
for i in range(len(dust)):
    print(i, dust[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
