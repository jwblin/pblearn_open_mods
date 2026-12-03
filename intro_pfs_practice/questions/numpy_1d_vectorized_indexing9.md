---
id: intro_pfs_practice.numpy_1d_vectorized_indexing9
type: code
title: Counting brittle alloy samples
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A metallurgist records the impact toughness (in joules) of `5` alloy
samples: `[18, 42, 25, 12, 30]`. Import `numpy` under its conventional
alias `np`. Assign `toughness` the array built from that list, then
print how many samples count as brittle -- below `20` joules -- with no
explicit loop.

```starter
# your code here
```

```expected
2
```

```solution
import numpy as np

toughness = np.array([18, 42, 25, 12, 30])
print((toughness < 20).sum())
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
