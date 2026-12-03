---
id: intro_pfs_practice.numpy_1d_vectorized_indexing3
type: code
title: Selecting undersized rivets from a quality check
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A structural engineer measures the shank diameter (in mm) of `6` rivets
pulled from a batch: `[6.0, 5.4, 6.1, 5.2, 5.9, 6.0]`. Import `numpy`
under its conventional alias `np`. Assign `diameter` the array built
from that list, then print only the rivets with a diameter below `5.5`
mm, which fail the spec.

```starter
# your code here
```

```expected
[5.4 5.2]
```

```solution
import numpy as np

diameter = np.array([6.0, 5.4, 6.1, 5.2, 5.9, 6.0])
print(diameter[diameter < 5.5])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
