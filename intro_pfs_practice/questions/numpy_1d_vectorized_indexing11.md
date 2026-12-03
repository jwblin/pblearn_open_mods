---
id: intro_pfs_practice.numpy_1d_vectorized_indexing11
type: code
title: Counting infected cases above an outbreak threshold
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
An epidemiologist records the daily new-case count over `6` days: `[12,
35, 48, 20, 55, 30]`. Import `numpy` under its conventional alias `np`.
Assign `new_cases` the array built from that list, then print how many
days exceeded `30` cases, with no explicit loop.

```starter
# your code here
```

```expected
3
```

```solution
import numpy as np

new_cases = np.array([12, 35, 48, 20, 55, 30])
print((new_cases > 30).sum())
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
