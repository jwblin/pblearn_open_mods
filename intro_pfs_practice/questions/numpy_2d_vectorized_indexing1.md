---
id: intro_pfs_practice.numpy_2d_vectorized_indexing1
type: code
title: Selecting overcharged battery cells in a rack
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
An electrochemist tests `9` lithium cells arranged in a `3`-row,
`3`-column rack, recording voltage (in volts): `[[3.6, 4.25, 3.9], [4.3,
3.7, 4.15], [3.8, 4.1, 4.4]]`. Import `numpy` under its conventional
alias `np`. Assign `cell_voltage` the array built from that nested list,
then print only the entries above `4.2`.

```starter
# your code here
```

```expected
[4.25 4.3  4.4 ]
```

```solution
import numpy as np

cell_voltage = np.array([[3.6, 4.25, 3.9], [4.3, 3.7, 4.15], [3.8, 4.1, 4.4]])
print(cell_voltage[cell_voltage > 4.2])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
