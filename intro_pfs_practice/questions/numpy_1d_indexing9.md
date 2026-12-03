---
id: intro_pfs_practice.numpy_1d_indexing9
type: code
title: Accessing the second-to-last avalanche-risk score
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A snow-safety team scores avalanche risk once a day over `5` days, in order:
`[2, 3, 4, 5, 3]`. Import `numpy` under its conventional alias `np`. Assign
`risk_scores` the array built from that list, then print the second-to-last
day's score, without counting how many scores there are.

```starter
# your code here
```

```expected
5
```

```solution
import numpy as np

risk_scores = np.array([2, 3, 4, 5, 3])
print(risk_scores[-2])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
