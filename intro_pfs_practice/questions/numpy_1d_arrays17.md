---
id: intro_pfs_practice.numpy_1d_arrays17
type: code
title: Counting down the days until a follow-up visit
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A clinic's countdown to a patient's follow-up visit starts at `14` days and
decreases by `2` each day, stopping before it reaches `0`. Import `numpy` under
its conventional alias `np`. Assign `countdown` that array, then print
`countdown`.

```starter
# your code here
```

```expected
[14 12 10  8  6  4  2]
```

```solution
import numpy as np

countdown = np.arange(14, 0, -2)
print(countdown)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
