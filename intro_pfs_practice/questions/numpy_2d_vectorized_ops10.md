---
id: intro_pfs_practice.numpy_2d_vectorized_ops10
type: code
title: Computing total drug exposure across a grid of trial arms
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A pharmacologist tracks `2` trial arms across `3` weekly doses (in mg):
`[[100.0, 120.0, 140.0], [80.0, 90.0, 100.0]]`, and how many patients received
each dose: `[[10, 12, 8], [15, 14, 11]]`. Import `numpy` under its conventional
alias `np`. Assign `dose` and `patients` the arrays built from those nested
lists. Compute the total drug exposure at every position,

$$\text{exposure} = \text{dose} \times \text{patients}$$

applied to both arrays at once, with no explicit loop. Assign `exposure` the
result and print it.

```starter
# your code here
```

```expected
[[1000. 1440. 1120.]
 [1200. 1260. 1100.]]
```

```solution
import numpy as np

dose = np.array([[100.0, 120.0, 140.0], [80.0, 90.0, 100.0]])
patients = np.array([[10, 12, 8], [15, 14, 11]])
exposure = dose * patients
print(exposure)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
