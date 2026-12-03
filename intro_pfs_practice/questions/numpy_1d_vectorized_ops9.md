---
id: intro_pfs_practice.numpy_1d_vectorized_ops9
type: code
title: Computing net migration between two bird counts
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A biologist recorded bird counts at `4` wetlands in two consecutive surveys:
`survey1 = [60, 45, 30, 50]`, `survey2 = [55, 48, 35, 50]`. Import `numpy`
under its conventional alias `np`. Assign `survey1` and `survey2` the arrays
built from those lists. Compute the change in count at each wetland,

$$\text{change} = \text{survey2} - \text{survey1}$$

applied to both arrays at once, with no explicit loop. Assign `change` the
result and print it.

```starter
# your code here
```

```expected
[-5  3  5  0]
```

```solution
import numpy as np

survey1 = np.array([60, 45, 30, 50])
survey2 = np.array([55, 48, 35, 50])
change = survey2 - survey1
print(change)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
