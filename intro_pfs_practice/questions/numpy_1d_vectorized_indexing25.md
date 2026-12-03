---
id: intro_pfs_practice.numpy_1d_vectorized_indexing25
type: code
title: Selecting unstable slope readings from a tiltmeter
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A geotechnical engineer records slope tilt (in degrees) from a hillside
sensor over `5` readings: `[2.1, -6.5, 1.8, 7.2, -1.0]`. Import `numpy`
under its conventional alias `np`. Assign `tilt` the array built from
that list, then print only the readings that indicate instability --
below `-5.0` or above `5.0` degrees.

```starter
# your code here
```

```expected
[-6.5  7.2]
```

```solution
import numpy as np

tilt = np.array([2.1, -6.5, 1.8, 7.2, -1.0])
print(tilt[(tilt < -5.0) | (tilt > 5.0)])
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
