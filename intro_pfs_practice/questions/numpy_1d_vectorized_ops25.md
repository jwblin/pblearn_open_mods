---
id: intro_pfs_practice.numpy_1d_vectorized_ops25
type: code
title: Computing the tidal range at coastal stations
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
An oceanographer records `4` coastal stations' high-tide level (in meters):
`[3.2, 2.8, 4.0, 3.5]`, and low-tide level: `[0.5, 0.6, 0.4, 0.5]`. Import
`numpy` under its conventional alias `np`. Assign `high_tide` and `low_tide`
the arrays built from those lists. Compute the tidal range at each station,

$$\text{range} = \text{high\_tide} - \text{low\_tide}$$

applied to both arrays at once, with no explicit loop. Assign `tidal_range` the
result and print it.

```starter
# your code here
```

```expected
[2.7 2.2 3.6 3. ]
```

```solution
import numpy as np

high_tide = np.array([3.2, 2.8, 4.0, 3.5])
low_tide = np.array([0.5, 0.6, 0.4, 0.5])
tidal_range = high_tide - low_tide
print(tidal_range)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
