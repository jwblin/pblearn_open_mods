---
id: intro_pfs_practice.data_cleaning50
type: code
title: Counting and zeroing a clipped-signal sentinel convention
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
Not every sentinel is a very negative number: a data-logger here marks a
clipped (overflowed) signal reading with `9999` instead, over `5`
readings: `[1.5, 9999, 2.0, 9999, 1.8]`. Import `numpy` under its
conventional alias `np`. Assign `signal_log` the array built from that
list. With no explicit loop, print how many entries equal `9999`, then
replace every one of those entries with `0` in place and print
`signal_log`.

```starter
# your code here
```

```expected
2
[1.5 0.  2.  0.  1.8]
```

```solution
import numpy as np

signal_log = np.array([1.5, 9999, 2.0, 9999, 1.8])
mask = signal_log == 9999
overflow_count = mask.sum()
signal_log[mask] = 0
print(overflow_count)
print(signal_log)
```
