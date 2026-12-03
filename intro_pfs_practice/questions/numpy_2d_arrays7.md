---
id: intro_pfs_practice.numpy_2d_arrays7
type: code
title: Recording a grid of river turbidity readings
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A limnologist records water turbidity (in NTU) at `2` river sites across `3`
sampling days, arranged one row per site and one column per day: `[[12.5, 14.0,
11.8], [25.3, 28.1, 22.7]]`. Import `numpy` under its conventional alias `np`.
Assign `turbidity` the array built from that nested list, then print
`turbidity`.

```starter
# your code here
```

```expected
[[12.5 14.  11.8]
 [25.3 28.1 22.7]]
```

```solution
import numpy as np

turbidity = np.array([[12.5, 14.0, 11.8], [25.3, 28.1, 22.7]])
print(turbidity)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
