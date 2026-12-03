---
id: intro_pfs_practice.numpy_1d_vectorized_indexing26
type: code
title: Selecting off-spec resistor values from a test batch
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An electrical engineer measures the resistance (in ohms) of `6`
resistors pulled from a batch rated at `100` ohms: `[98, 112, 100, 85,
103, 120]`. Import `numpy` under its conventional alias `np`. Assign
`resistance` the array built from that list, then print only the
resistors that are out of spec -- below `90` or above `110` ohms.

```starter
# your code here
```

```expected
[112  85 120]
```

```solution
import numpy as np

resistance = np.array([98, 112, 100, 85, 103, 120])
print(resistance[(resistance < 90) | (resistance > 110)])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
