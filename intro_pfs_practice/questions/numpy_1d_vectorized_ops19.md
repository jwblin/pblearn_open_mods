---
id: intro_pfs_practice.numpy_1d_vectorized_ops19
type: code
title: Computing sound intensity from amplitude readings
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
An acoustics lab records `4` sound-wave amplitudes: `[2.0, 3.0, 4.0, 5.0]`.
Import `numpy` under its conventional alias `np`. Assign `amplitudes` the array
built from that list. Intensity is proportional to the square of the amplitude,

$$\text{intensity} = \text{amplitude}^2$$

applied to the whole array at once, with no explicit loop. Assign `intensity`
the result and print it.

```starter
# your code here
```

```expected
[ 4.  9. 16. 25.]
```

```solution
import numpy as np

amplitudes = np.array([2.0, 3.0, 4.0, 5.0])
intensity = amplitudes ** 2
print(intensity)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
