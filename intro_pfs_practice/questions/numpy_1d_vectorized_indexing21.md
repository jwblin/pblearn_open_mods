---
id: intro_pfs_practice.numpy_1d_vectorized_indexing21
type: code
title: Selecting viable incubation temperatures for a culture
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A microbiologist records incubator temperature (in Celsius) over `5`
checks: `[35, 39, 30, 37, 42]`. Import `numpy` under its conventional
alias `np`. Assign `incubator_temp` the array built from that list, then
print only the readings within the viable range of `35` to `39` degrees,
inclusive of both ends.

```starter
# your code here
```

```expected
[35 39 37]
```

```solution
import numpy as np

incubator_temp = np.array([35, 39, 30, 37, 42])
print(incubator_temp[(incubator_temp >= 35) & (incubator_temp <= 39)])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
