---
id: intro_pfs_practice.numpy_2d_arrays25
type: code
title: Checking the shape of a bridge-cable tension grid
teaches: numpy_2d_arrays
requires: numpy_1d_arrays
---
A civil engineer records cable tension (in kN) at `2` anchor points across `6`
seasonal inspections, arranged one row per anchor point and one column per
inspection: `[[210, 208, 212, 209, 211, 207], [195, 193, 197, 194, 196, 192]]`.
Import `numpy` under its conventional alias `np`. Assign `tension` the array
built from that nested list, then print its shape.

```starter
# your code here
```

```expected
(2, 6)
```

```solution
import numpy as np

tension = np.array(
    [[210, 208, 212, 209, 211, 207], [195, 193, 197, 194, 196, 192]]
)
print(tension.shape)
```

```learn_more
For more information on creating basic two-dimensional NumPy
arrays, see Sections 7.2.1-7.2.2 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
