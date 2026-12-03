---
id: intro_pfs_practice.numpy_1d_vectorized_indexing18
type: code
title: Selecting alloy samples within a target hardness range
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A materials scientist measures the hardness (in Brinell units) of `5`
alloy samples: `[180, 95, 210, 140, 230]`. Import `numpy` under its
conventional alias `np`. Assign `hardness` the array built from that
list, then print only the samples whose hardness falls within the target
range of `120` to `200`, inclusive of both ends.

```starter
# your code here
```

```expected
[180 140]
```

```solution
import numpy as np

hardness = np.array([180, 95, 210, 140, 230])
print(hardness[(hardness >= 120) & (hardness <= 200)])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
