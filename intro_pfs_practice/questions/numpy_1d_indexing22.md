---
id: intro_pfs_practice.numpy_1d_indexing22
type: code
title: Looping over fish-tagging weights with their position
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic
---
A marine biologist records `5` tagged fish weights (in kg): `[2.1, 3.4, 1.8,
2.9, 3.0]`. Import `numpy` under its conventional alias `np`. Assign `weights`
the array built from that list. Using a for loop, print each weight alongside
its position in the record, starting the count at `0`, with the position and
the weight separated by a space.

```starter
# your code here
```

```expected
0 2.1
1 3.4
2 1.8
3 2.9
4 3.0
```

```solution
import numpy as np

weights = np.array([2.1, 3.4, 1.8, 2.9, 3.0])
for i in range(len(weights)):
    print(i, weights[i])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
