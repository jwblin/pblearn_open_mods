---
id: intro_pfs_practice.numpy_1d_arrays24
type: code
title: Counting how many doses were recorded
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A clinic recorded the following doses (in mg) given to patients today: `[250,
500, 125, 375, 250, 500]`. Import `numpy` under its conventional alias `np`.
Assign `doses` the array created from that list, then print how many doses it
contains.

```starter
# your code here
```

```expected
6
```

```solution
import numpy as np

doses = np.array([250, 500, 125, 375, 250, 500])
print(len(doses))
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
