---
id: intro_pfs_practice.numpy_2d_vectorized_ops15
type: code
title: Converting a grid of pipeline flow rates to cubic meters per hour
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A petroleum engineer records flow rate (in $\text{m}^3\text{/min}$) at `2`
pipelines across `2` checkpoints, arranged one row per pipeline and one column
per checkpoint: `[[12.0, 15.0], [8.0, 10.0]]`. Import `numpy` under its
conventional alias `np`. Assign `flow_per_min` the array built from that nested
list. Convert every rate in the grid to cubic meters per hour,

$$\text{flow\_per\_hour} = \text{flow\_per\_min} \times 60$$

applied to the whole grid at once, with no explicit loop. Assign
`flow_per_hour` the result and print it.

```starter
# your code here
```

```expected
[[720. 900.]
 [480. 600.]]
```

```solution
import numpy as np

flow_per_min = np.array([[12.0, 15.0], [8.0, 10.0]])
flow_per_hour = flow_per_min * 60
print(flow_per_hour)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
