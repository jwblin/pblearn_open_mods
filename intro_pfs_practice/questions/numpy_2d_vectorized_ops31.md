---
id: intro_pfs_practice.numpy_2d_vectorized_ops31
type: code
title: Applying a per-channel gain adjustment to audio levels
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A sound engineer records signal levels (in dB) for `2` recordings across `3`
channels, arranged one row per recording and one column per channel: `[[60.0,
55.0, 50.0], [65.0, 58.0, 52.0]]`. Each channel has its own fixed gain
adjustment, applied to every recording the same way: `[3.0, -2.0, 1.0]`. Import
`numpy` under its conventional alias `np`. Assign `levels` the array built from
the grid, and `gain` the array built from the adjustment list. Add each
channel's own gain to its own column, in every recording, with no explicit
loop. Assign `adjusted` the result and print it.

```starter
# your code here
```

```expected
[[63. 53. 51.]
 [68. 56. 53.]]
```

```solution
import numpy as np

levels = np.array([[60.0, 55.0, 50.0], [65.0, 58.0, 52.0]])
gain = np.array([3.0, -2.0, 1.0])
adjusted = levels + gain
print(adjusted)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
