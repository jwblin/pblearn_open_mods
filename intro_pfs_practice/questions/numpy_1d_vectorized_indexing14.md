---
id: intro_pfs_practice.numpy_1d_vectorized_indexing14
type: code
title: Zeroing out invalid negative porosity readings
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A geologist's automated core logger records rock porosity (as a
percentage) over `5` samples, but a calibration glitch occasionally
records a negative value: `[18, -4, 22, -2, 15]`. Import `numpy` under
its conventional alias `np`. Assign `porosity` the array built from that
list. Replace every negative reading with `0`, in place, with no
explicit loop, then print `porosity`.

```starter
# your code here
```

```expected
[18  0 22  0 15]
```

```solution
import numpy as np

porosity = np.array([18, -4, 22, -2, 15])
porosity[porosity < 0] = 0
print(porosity)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
