---
id: intro_pfs_practice.numpy_2d_vectorized_indexing18
type: code
title: Selecting normal resting heart rates from a clinic chart
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A physician records resting heart rate (in beats per minute) for `9`
patients arranged in a `3`-row, `3`-column clinic chart: `[[58, 72, 95],
[65, 110, 80], [60, 100, 92]]`. Import `numpy` under its conventional
alias `np`. Assign `heart_rate` the array built from that nested list,
then print only the entries that fall within the range of `60` to `100`,
inclusive of both ends.

```starter
# your code here
```

```expected
[ 72  95  65  80  60 100  92]
```

```solution
import numpy as np

heart_rate = np.array([[58, 72, 95], [65, 110, 80], [60, 100, 92]])
print(heart_rate[(heart_rate >= 60) & (heart_rate <= 100)])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
