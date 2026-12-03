---
id: intro_pfs_practice.numpy_1d_vectorized_indexing22
type: code
title: Selecting safe tensile loads from a stress test
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A structural engineer records the load (in kN) applied at `6` steps of a
tensile test: `[50, 120, 85, 160, 95, 40]`. Import `numpy` under its
conventional alias `np`. Assign `load` the array built from that list,
then print only the steps within the safe operating range of `45` to
`100` kN, inclusive of both ends.

```starter
# your code here
```

```expected
[50 85 95]
```

```solution
import numpy as np

load = np.array([50, 120, 85, 160, 95, 40])
print(load[(load >= 45) & (load <= 100)])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
