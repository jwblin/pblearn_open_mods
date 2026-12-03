---
id: intro_pfs_practice.numpy_1d_arrays22
type: code
title: Recording reference densities from a calibration tuple
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A geologist keeps `3` fixed reference densities (in $\text{g/cm}^3$) for
calibrating a density meter, recorded as the tuple `(2.7, 3.0, 2.85)`. Import
`numpy` under its conventional alias `np`. Assign `ref_densities` the array
built from that data, then print `ref_densities`.

```starter
# your code here
```

```expected
[2.7  3.   2.85]
```

```solution
import numpy as np

ref_densities = np.array((2.7, 3.0, 2.85))
print(ref_densities)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
