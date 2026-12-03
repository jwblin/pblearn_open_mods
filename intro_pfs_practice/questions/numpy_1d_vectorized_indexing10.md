---
id: intro_pfs_practice.numpy_1d_vectorized_indexing10
type: code
title: Counting thrust anomalies during a rocket static fire
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An aerospace engineer records thrust (in kN) at `6` moments during a
static-fire test: `[850, 920, 780, 905, 760, 898]`. Import `numpy` under
its conventional alias `np`. Assign `thrust` the array built from that
list, then print how many readings fall below `800` kN, with no explicit
loop.

```starter
# your code here
```

```expected
2
```

```solution
import numpy as np

thrust = np.array([850, 920, 780, 905, 760, 898])
print((thrust < 800).sum())
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
