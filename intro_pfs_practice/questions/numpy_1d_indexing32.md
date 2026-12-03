---
id: intro_pfs_practice.numpy_1d_indexing32
type: code
title: Classifying blood-pressure changes between checkups
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A nurse records `5` systolic blood-pressure readings (in mmHg) from successive
checkups: `[120, 128, 126, 135, 135]`. Import `numpy` under its conventional
alias `np`. Assign `bp` the array built from that list. Using a for loop,
compare each reading to the one right after it. For each such pair, print
`rise` if it increased by more than `5` mmHg, `fall` if it decreased, or
`steady` otherwise.

```starter
# your code here
```

```expected
rise
fall
rise
steady
```

```solution
import numpy as np

bp = np.array([120, 128, 126, 135, 135])
for i in range(len(bp) - 1):
    diff = bp[i + 1] - bp[i]
    if diff > 5:
        print("rise")
    elif diff < 0:
        print("fall")
    else:
        print("steady")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
