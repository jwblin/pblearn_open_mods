---
id: intro_pfs_practice.numpy_2d_arrays30
type: code
title: Recording rock-sample densities from a tuple of tuples
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A geologist records the densities (in $\text{g/cm}^3$) of `3` rock samples,
each measured by `2` different methods, recorded as the tuple of tuples
`((2.65, 3.1), (2.9, 2.75), (3.3, 2.8))`. Import `numpy` under its conventional
alias `np`. Assign `densities` the array built from that data, then print
`densities`.

```starter
# your code here
```

```expected
[[2.65 3.1 ]
 [2.9  2.75]
 [3.3  2.8 ]]
```

```solution
import numpy as np

densities = np.array(((2.65, 3.1), (2.9, 2.75), (3.3, 2.8)))
print(densities)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
