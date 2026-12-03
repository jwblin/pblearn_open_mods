---
id: intro_pfs_practice.numpy_2d_indexing5
type: code
title: Accessing a single solar-flux reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays
---
A heliophysicist records solar flux (in watts per square meter) from `4`
panels across `3` mission days, arranging readings one row per panel and
one column per day: `[[1361, 1358, 1363], [1340, 1345, 1338], [1370,
1372, 1365], [1352, 1350, 1355]]`. Import `numpy` under its conventional
alias `np`. Assign `flux` the array built from that nested list, then
print the reading from the fourth row's second column.

```starter
# your code here
```

```expected
1350
```

```solution
import numpy as np

flux = np.array([[1361, 1358, 1363], [1340, 1345, 1338], [1370, 1372, 1365], [1352, 1350, 1355]])
print(flux[3, 1])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
