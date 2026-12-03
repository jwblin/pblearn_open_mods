---
id: intro_pfs_practice.numpy_2d_vectorized_indexing8
type: code
title: Selecting brittle alloy samples from a test grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A metallurgist measures the impact toughness (in joules) of `9` alloy
samples arranged in a `3`-row, `3`-column test-grid layout: `[[18, 42,
25], [12, 30, 22], [38, 15, 28]]`. Import `numpy` under its conventional
alias `np`. Assign `toughness` the array built from that nested list,
then print only the entries below `20`.

```starter
# your code here
```

```expected
[18 12 15]
```

```solution
import numpy as np

toughness = np.array([[18, 42, 25], [12, 30, 22], [38, 15, 28]])
print(toughness[toughness < 20])
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
