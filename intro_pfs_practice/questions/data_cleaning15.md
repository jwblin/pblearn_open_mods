---
id: intro_pfs_practice.data_cleaning15
type: code
title: Zeroing out-of-range depth readings in a sonar grid
teaches: data_cleaning
requires: numpy_2d_vectorized_indexing
---
Depth can never physically read below `0`; a negative reading in the
logged grid means the sonar glitched, not a real measurement. A `2`-row,
`3`-column grid records: `[[12.0, -1, 15.0], [10.5, 13.0, -1]]`. Import
`numpy` under its conventional alias `np`. Assign `depth_grid` the array
built from that nested list. Replace every negative entry with `0`, in
place, with no explicit loop, then print `depth_grid`.

```starter
# your code here
```

```expected
[[12.   0.  15. ]
 [10.5 13.   0. ]]
```

```solution
import numpy as np

depth_grid = np.array([[12.0, -1, 15.0], [10.5, 13.0, -1]])
depth_grid[depth_grid < 0] = 0
print(depth_grid)
```
