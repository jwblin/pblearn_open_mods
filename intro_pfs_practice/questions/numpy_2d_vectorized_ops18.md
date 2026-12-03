---
id: intro_pfs_practice.numpy_2d_vectorized_ops18
type: code
title: Tripling a grid of lab culture growth counts
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A microbiologist records colony counts at `2` petri dishes across `2` time
points, arranged one row per dish and one column per time point: `[[12, 30],
[8, 20]]`. Import `numpy` under its conventional alias `np`. Assign `counts`
the array built from that nested list. A model predicts the colony count will
triple by the next check,

$$\text{projected} = \text{counts} \times 3$$

applied to the whole grid at once, with no explicit loop. Assign `projected`
the result and print it.

```starter
# your code here
```

```expected
[[36 90]
 [24 60]]
```

```solution
import numpy as np

counts = np.array([[12, 30], [8, 20]])
projected = counts * 3
print(projected)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
