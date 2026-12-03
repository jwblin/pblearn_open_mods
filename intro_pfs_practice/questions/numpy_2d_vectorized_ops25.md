---
id: intro_pfs_practice.numpy_2d_vectorized_ops25
type: code
title: Totaling power output across every wind turbine
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A wind-farm operator records power output (in kW) from `4` turbines over `2`
hours, arranged one row per turbine and one column per hour: `[[100, 110], [95,
90], [120, 115], [80, 85]]`. Import `numpy` under its conventional alias `np`.
Assign `power` the array built from that nested list. Compute the total power
generated in each hour, added up across every turbine, with no explicit loop.
Assign `hour_totals` the result and print it.

```starter
# your code here
```

```expected
[395 400]
```

```solution
import numpy as np

power = np.array([[100, 110], [95, 90], [120, 115], [80, 85]])
hour_totals = power.sum(axis=0)
print(hour_totals)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
