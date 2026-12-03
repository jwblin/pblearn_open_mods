---
id: intro_pfs_practice.numpy_1d_vectorized_ops27
type: code
title: Scaling a recipe's ingredient amounts for a larger batch
teaches: numpy_1d_vectorized_ops
requires: numpy_1d_arrays, arithmetic
---
A food scientist records `4` ingredients' amount (in grams) for one batch:
`[250.0, 100.0, 50.0, 20.0]`. Import `numpy` under its conventional alias `np`.
Assign `unit_grams` the array built from that list. A production run makes `6`
batches at once,

$$\text{total\_grams} = \text{unit\_grams} \times 6$$

applied to the whole array at once, with no explicit loop. Assign `total_grams`
the result and print it.

```starter
# your code here
```

```expected
[1500.  600.  300.  120.]
```

```solution
import numpy as np

unit_grams = np.array([250.0, 100.0, 50.0, 20.0])
total_grams = unit_grams * 6
print(total_grams)
```

```learn_more
For more information on basic NumPy arrays, see Sections 5.2.6,
6.2.1-6.2.3, and 9.2.2 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
