---
id: intro_pfs_practice.numpy_2d_arrays3
type: code
title: Recording a grid of muscle activation readings
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A biomechanics lab records muscle activation (in mV) from `2` muscles over `4`
trials, arranged one row per muscle and one column per trial: `[[1.2, 1.5, 1.1,
1.4], [0.8, 0.9, 1.0, 0.7]]`. Import `numpy` under its conventional alias `np`.
Assign `activation` the array built from that nested list, then print
`activation`.

```starter
# your code here
```

```expected
[[1.2 1.5 1.1 1.4]
 [0.8 0.9 1.  0.7]]
```

```solution
import numpy as np

activation = np.array([[1.2, 1.5, 1.1, 1.4], [0.8, 0.9, 1.0, 0.7]])
print(activation)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
