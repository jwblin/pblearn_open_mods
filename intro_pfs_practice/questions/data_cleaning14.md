---
id: intro_pfs_practice.data_cleaning14
type: code
title: Zeroing out-of-range chlorine readings in a pool-monitor log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
Chlorine concentration can never physically read below `0`; a negative
reading means the sensor glitched, not a real measurement, over `5`
readings: `[1.2, -0.5, 1.5, 1.1, -0.2]`. Import `numpy` under its
conventional alias `np`. Assign `chlorine` the array built from that
list. Replace every negative entry with `0`, in place, with no explicit
loop, then print `chlorine`.

```starter
# your code here
```

```expected
[1.2 0.  1.5 1.1 0. ]
```

```solution
import numpy as np

chlorine = np.array([1.2, -0.5, 1.5, 1.1, -0.2])
chlorine[chlorine < 0] = 0
print(chlorine)
```
