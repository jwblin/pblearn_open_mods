---
id: intro_pfs_practice.numpy_1d_arrays23
type: code
title: Recording reference pH values from a calibration tuple
teaches: numpy_1d_arrays
requires: lists, modules_imports, functions_basic
---
A chemist keeps `3` fixed reference pH values for calibrating a pH meter,
recorded as the tuple `(4.0, 7.0, 10.0)`. Import `numpy` under its conventional
alias `np`. Assign `ref_ph` the array built from that data, then print
`ref_ph`.

```starter
# your code here
```

```expected
[ 4.  7. 10.]
```

```solution
import numpy as np

ref_ph = np.array((4.0, 7.0, 10.0))
print(ref_ph)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
