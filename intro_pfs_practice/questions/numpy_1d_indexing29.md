---
id: intro_pfs_practice.numpy_1d_indexing29
type: code
title: Looping over volcanic-ash-cloud readings in reverse
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A volcanologist records ash-cloud height (in km) at `5` successive moments:
`[2.0, 4.5, 6.0, 3.5, 1.0]`. Import `numpy` under its conventional alias `np`.
Assign `ash` the array built from that list. Using a for loop, print the
readings in reverse order, most recent to earliest.

```starter
# your code here
```

```expected
1.0
3.5
6.0
4.5
2.0
```

```solution
import numpy as np

ash = np.array([2.0, 4.5, 6.0, 3.5, 1.0])
for i in range(len(ash) - 1, -1, -1):
    print(ash[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
