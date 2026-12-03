---
id: intro_pfs_practice.numpy_1d_vectorized_indexing15
type: code
title: Flooring under-range pH readings to a minimum
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A chemist records the pH of `5` samples drawn from a reaction vessel:
`[6.8, 3.2, 7.1, 2.5, 6.5]`. Import `numpy` under its conventional alias
`np`. Assign `ph` the array built from that list. Raise every reading
below `4.0` up to `4.0`, in place, with no explicit loop, then print
`ph`.

```starter
# your code here
```

```expected
[6.8 4.  7.1 4.  6.5]
```

```solution
import numpy as np

ph = np.array([6.8, 3.2, 7.1, 2.5, 6.5])
ph[ph < 4.0] = 4.0
print(ph)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
