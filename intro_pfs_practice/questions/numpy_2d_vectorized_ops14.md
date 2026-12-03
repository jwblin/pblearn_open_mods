---
id: intro_pfs_practice.numpy_2d_vectorized_ops14
type: code
title: Halving a grid of radiation exposure readings
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A medical physicist records radiation exposure (in mSv) at `2` monitoring
badges across `3` shifts, arranged one row per badge and one column per shift:
`[[4.0, 6.0, 2.0], [8.0, 10.0, 12.0]]`. Import `numpy` under its conventional
alias `np`. Assign `exposure` the array built from that nested list. A revised
shielding plan is expected to cut every exposure value in half,

$$\text{projected} = \frac{\text{exposure}}{2}$$

applied to the whole grid at once, with no explicit loop. Assign `projected`
the result and print it.

```starter
# your code here
```

```expected
[[2. 3. 1.]
 [4. 5. 6.]]
```

```solution
import numpy as np

exposure = np.array([[4.0, 6.0, 2.0], [8.0, 10.0, 12.0]])
projected = exposure / 2
print(projected)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
