---
id: intro_pfs_practice.numpy_2d_vectorized_indexing9
type: code
title: Selecting noisy positions from a studio noise-floor grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An acoustics engineer measures ambient noise floor (in dB) at `9`
microphone positions arranged in a `3`-row, `3`-column studio grid:
`[[22, 35, 18], [40, 25, 30], [19, 38, 28]]`. Import `numpy` under its
conventional alias `np`. Assign `noise_floor` the array built from that
nested list, then print only the entries above `30`.

```starter
# your code here
```

```expected
[35 40 38]
```

```solution
import numpy as np

noise_floor = np.array([[22, 35, 18], [40, 25, 30], [19, 38, 28]])
print(noise_floor[noise_floor > 30])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
