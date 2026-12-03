---
id: intro_pfs_practice.numpy_1d_vectorized_indexing20
type: code
title: Selecting normal resting heart rates from a clinic log
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A physician records the resting heart rate (in beats per minute) of `6`
patients: `[58, 72, 95, 65, 110, 80]`. Import `numpy` under its
conventional alias `np`. Assign `heart_rate` the array built from that
list, then print only the patients within the normal range of `60` to
`100` bpm, inclusive of both ends.

```starter
# your code here
```

```expected
[72 95 65 80]
```

```solution
import numpy as np

heart_rate = np.array([58, 72, 95, 65, 110, 80])
print(heart_rate[(heart_rate >= 60) & (heart_rate <= 100)])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
