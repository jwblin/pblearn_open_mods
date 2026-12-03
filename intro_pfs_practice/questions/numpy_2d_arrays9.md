---
id: intro_pfs_practice.numpy_2d_arrays9
type: code
title: Creating a placeholder grid for specimen stress tests
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A materials lab plans to test `3` specimens at `3` time points each, and needs
a grid to hold the stress readings once collection starts: `3` rows (one per
specimen), `3` columns (one per time point), all zero for now. Import `numpy`
under its conventional alias `np`. Assign `stress` an array holding that grid
of zeros, then print `stress`.

```starter
# your code here
```

```expected
[[0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]]
```

```solution
import numpy as np

stress = np.zeros((3, 3))
print(stress)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
