---
id: intro_pfs_practice.numpy_1d_indexing2
type: code
title: Accessing a single genetic-marker expression level
teaches: numpy_1d_indexing
requires: numpy_1d_arrays
---
A geneticist records `6` expression levels for one marker across samples:
`[1.2, 3.4, 2.1, 5.6, 4.3, 2.9]`. Import `numpy` under its conventional alias
`np`. Assign `expression` the array built from that list, then print the fourth
sample's expression level.

```starter
# your code here
```

```expected
5.6
```

```solution
import numpy as np

expression = np.array([1.2, 3.4, 2.1, 5.6, 4.3, 2.9])
print(expression[3])
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
