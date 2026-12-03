---
id: intro_pfs_practice.numpy_1d_indexing37
type: code
title: Flagging days when wildfire acreage more than doubled
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A wildfire-response team records total burned acreage over `5` days: `[50, 120,
110, 260, 270]`. Import `numpy` under its conventional alias `np`. Assign
`acreage` the array built from that list. Using a for loop, compare each day's
acreage to the next day's. For each such pair, print `alert: acreage more than
doubled` if the next day's total is more than double the current day's;
otherwise print `acreage increased`, `acreage decreased` or `acreage steady`,
whichever correctly describes the change.

```starter
# your code here
```

```expected
alert: acreage more than doubled
acreage decreased
alert: acreage more than doubled
acreage increased
```

```solution
import numpy as np

acreage = np.array([50, 120, 110, 260, 270])
for i in range(len(acreage) - 1):
    diff = acreage[i + 1] - acreage[i]
    if acreage[i + 1] > 2 * acreage[i]:
        print("alert: acreage more than doubled")
    elif diff > 0:
        print("acreage increased")
    elif diff < 0:
        print("acreage decreased")
    else:
        print("acreage steady")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
