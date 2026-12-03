---
id: intro_pfs_practice.numpy_2d_vectorized_ops16
type: code
title: Scaling a grid of textile sample weights to a standard area
teaches: numpy_2d_vectorized_ops
requires: numpy_2d_arrays, numpy_1d_vectorized_ops
---
A textile engineer records fabric weight (in grams) measured on a `2`-row,
`2`-column grid of sample squares: `[[5.0, 6.0], [4.5, 5.5]]`. Import `numpy`
under its conventional alias `np`. Assign `sample_weight` the array built from
that nested list. Each square is one-tenth of a square meter, so scaling every
value up gives weight per square meter,

$$\text{gsm} = \text{sample\_weight} \times 10$$

applied to the whole grid at once, with no explicit loop. Assign `gsm` the
result and print it.

```starter
# your code here
```

```expected
[[50. 60.]
 [45. 55.]]
```

```solution
import numpy as np

sample_weight = np.array([[5.0, 6.0], [4.5, 5.5]])
gsm = sample_weight * 10
print(gsm)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
