---
id: intro_pfs_practice.numpy_1d_vectorized_indexing16
type: code
title: Capping an actuator's current draw at a safe limit
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A mechanical engineer logs the current (in amps) drawn by an actuator
over `6` cycles: `[2.1, 5.8, 3.0, 6.2, 4.5, 2.8]`. Import `numpy` under
its conventional alias `np`. Assign `current_draw` the array built from
that list. Cap every reading above `5.0` amps down to `5.0`, in place,
with no explicit loop, then print `current_draw`.

```starter
# your code here
```

```expected
[2.1 5.  3.  5.  4.5 2.8]
```

```solution
import numpy as np

current_draw = np.array([2.1, 5.8, 3.0, 6.2, 4.5, 2.8])
current_draw[current_draw > 5.0] = 5.0
print(current_draw)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
