---
id: intro_pfs_practice.data_cleaning49
type: code
title: Counting and zeroing a saturated-current sentinel convention
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
Not every sentinel is a very negative number: a data-logger here marks a
saturated (overflowed) current reading with `9999` instead, over `5`
readings: `[2.1, 9999, 3.4, 9999, 2.8]`. Import `numpy` under its
conventional alias `np`. Assign `current_log` the array built from that
list. With no explicit loop, print how many entries equal `9999`, then
replace every one of those entries with `0` in place and print
`current_log`.

```starter
# your code here
```

```expected
2
[2.1 0.  3.4 0.  2.8]
```

```solution
import numpy as np

current_log = np.array([2.1, 9999, 3.4, 9999, 2.8])
mask = current_log == 9999
overflow_count = mask.sum()
current_log[mask] = 0
print(overflow_count)
print(current_log)
```
