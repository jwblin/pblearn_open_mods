---
id: intro_pfs_practice.numpy_1d_vectorized_indexing17
type: code
title: Zeroing out contaminated soil-lead readings below a limit
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An environmental scientist records soil lead concentration (in ppm) at
`5` sites, but a sensor glitch occasionally records a negative value:
`[12, -3, 18, -1, 9]`. Import `numpy` under its conventional alias `np`.
Assign `lead_ppm` the array built from that list. Replace every negative
reading with `0`, in place, with no explicit loop, then print
`lead_ppm`.

```starter
# your code here
```

```expected
[12  0 18  0  9]
```

```solution
import numpy as np

lead_ppm = np.array([12, -3, 18, -1, 9])
lead_ppm[lead_ppm < 0] = 0
print(lead_ppm)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
