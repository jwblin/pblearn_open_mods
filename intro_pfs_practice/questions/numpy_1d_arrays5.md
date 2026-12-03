---
id: intro_pfs_practice.numpy_1d_arrays5
type: code
title: Recording the hardness of alloy samples
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A metallurgist measures the Rockwell hardness of `4` alloy samples: `[58.2,
61.0, 55.7, 63.4]`. Import `numpy` under its conventional alias `np`. Assign
`hardness` the array built from that list, then print `hardness`.

```starter
# your code here
```

```expected
[58.2 61.  55.7 63.4]
```

```solution
import numpy as np

hardness = np.array([58.2, 61.0, 55.7, 63.4])
print(hardness)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
