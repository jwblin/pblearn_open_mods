---
id: intro_pfs_practice.numpy_1d_arrays4
type: code
title: Recording noise levels from a sound meter
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A noise meter records `5` sound levels (in dB) over the course of a shift:
`[62.0, 75.5, 68.2, 80.1, 71.4]`. Import `numpy` under its conventional alias
`np`. Assign `levels` the array built from that list, then print `levels`.

```starter
# your code here
```

```expected
[62.  75.5 68.2 80.1 71.4]
```

```solution
import numpy as np

levels = np.array([62.0, 75.5, 68.2, 80.1, 71.4])
print(levels)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
