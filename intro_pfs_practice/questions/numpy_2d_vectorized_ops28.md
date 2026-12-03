---
id: intro_pfs_practice.numpy_2d_vectorized_ops28
type: code
title: Scaling output by a per-line efficiency factor
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A factory records output (in units) from `3` production lines over `2` shifts,
arranged one row per shift and one column per line: `[[100, 200, 150], [120,
180, 160]]`. Each line has its own fixed efficiency factor, applied to every
shift the same way: `[1.2, 0.8, 1.0]`. Import `numpy` under its conventional
alias `np`. Assign `output` the array built from the grid, and `efficiency` the
array built from the factor list. Multiply each line's own column by its
efficiency factor, in every shift, with no explicit loop. Assign `adjusted` the
result and print it.

```starter
# your code here
```

```expected
[[120. 160. 150.]
 [144. 144. 160.]]
```

```solution
import numpy as np

output = np.array([[100, 200, 150], [120, 180, 160]])
efficiency = np.array([1.2, 0.8, 1.0])
adjusted = output * efficiency
print(adjusted)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
