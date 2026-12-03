---
id: intro_pfs_practice.numpy_2d_vectorized_indexing27
type: code
title: Zeroing out invalid negative lead readings across a site grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An environmental scientist records soil lead concentration (in ppm) at
`9` sites arranged in a `3`-row, `3`-column grid, where a sensor glitch
occasionally records a negative value: `[[12, -3, 18], [-1, 9, 15], [-2,
20, 10]]`. Import `numpy` under its conventional alias `np`. Assign
`lead_ppm` the array built from that nested list. Replace every entry
below `0` up to `0`, in place, with no explicit loop, then print
`lead_ppm`.

```starter
# your code here
```

```expected
[[12  0 18]
 [ 0  9 15]
 [ 0 20 10]]
```

```solution
import numpy as np

lead_ppm = np.array([[12, -3, 18], [-1, 9, 15], [-2, 20, 10]])
lead_ppm[lead_ppm < 0] = 0
print(lead_ppm)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
