---
id: intro_pfs_practice.numpy_2d_arrays2
type: code
title: Recording a grid of soil pH readings
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A soil scientist records pH readings from `3` fields, each sampled at `2`
depths, arranged one row per field and one column per depth: `[[6.5, 6.2],
[7.1, 6.9], [5.8, 5.5]]`. Import `numpy` under its conventional alias `np`.
Assign `soil_ph` the array built from that nested list, then print `soil_ph`.

```starter
# your code here
```

```expected
[[6.5 6.2]
 [7.1 6.9]
 [5.8 5.5]]
```

```solution
import numpy as np

soil_ph = np.array([[6.5, 6.2], [7.1, 6.9], [5.8, 5.5]])
print(soil_ph)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
