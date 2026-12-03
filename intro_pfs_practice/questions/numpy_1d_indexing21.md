---
id: intro_pfs_practice.numpy_1d_indexing21
type: code
title: Looping over traffic-sensor counts with their position
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A traffic engineer records `5` vehicle counts at a crossing, one per hour:
`[120, 95, 140, 110, 130]`. Import `numpy` under its conventional alias `np`.
Assign `counts` the array built from that list. Using a for loop, print each
count alongside its position in the record, starting the count at `0`, with the
position and the count separated by a space.

```starter
# your code here
```

```expected
0 120
1 95
2 140
3 110
4 130
```

```solution
import numpy as np

counts = np.array([120, 95, 140, 110, 130])
for i in range(len(counts)):
    print(i, counts[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
