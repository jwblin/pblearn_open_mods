---
id: intro_pfs_practice.data_cleaning16
type: code
title: Zeroing out-of-range humidity readings in a greenhouse log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
Humidity can never physically read below `0`; a negative reading means
the sensor glitched, not a real measurement, over `5` readings: `[55.0,
-2.0, 48.0, 62.0, -1.0]`. Import `numpy` under its conventional alias
`np`. Assign `humidity` the array built from that list. Replace every
negative entry with `0`, in place, with no explicit loop, then print
`humidity`.

```starter
# your code here
```

```expected
[55.  0. 48. 62.  0.]
```

```solution
import numpy as np

humidity = np.array([55.0, -2.0, 48.0, 62.0, -1.0])
humidity[humidity < 0] = 0
print(humidity)
```
