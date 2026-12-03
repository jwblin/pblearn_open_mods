---
id: intro_pfs_practice.numpy_1d_indexing34
type: code
title: Classifying groundwater-well level changes
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A hydrogeologist records `5` monthly groundwater levels (in meters below
surface): `[12.0, 12.5, 11.0, 11.0, 9.5]`. Import `numpy` under its
conventional alias `np`. Assign `levels` the array built from that list. Using
a for loop, compare each month's level to the next. For each such pair, print
`dropping` if the level fell by more than `1.0` meter, `rising` if it rose, or
`stable` otherwise.

```starter
# your code here
```

```expected
rising
dropping
stable
dropping
```

```solution
import numpy as np

levels = np.array([12.0, 12.5, 11.0, 11.0, 9.5])
for i in range(len(levels) - 1):
    diff = levels[i + 1] - levels[i]
    if diff < -1.0:
        print("dropping")
    elif diff > 0:
        print("rising")
    else:
        print("stable")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
