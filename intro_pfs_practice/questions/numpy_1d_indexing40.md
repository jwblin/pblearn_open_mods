---
id: intro_pfs_practice.numpy_1d_indexing40
type: code
title: Classifying venom-potency changes between samples
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A toxicologist measures venom potency (in arbitrary units) across `5` samples:
`[3.0, 3.0, 5.5, 4.0, 4.0]`. Import `numpy` under its conventional alias `np`.
Assign `potency` the array built from that list. Using a for loop, compare each
sample's potency to the next. For each such pair, print `stronger` if it
increased, `weaker` if it decreased, or `same` if it stayed the same.

```starter
# your code here
```

```expected
same
stronger
weaker
same
```

```solution
import numpy as np

potency = np.array([3.0, 3.0, 5.5, 4.0, 4.0])
for i in range(len(potency) - 1):
    diff = potency[i + 1] - potency[i]
    if diff > 0:
        print("stronger")
    elif diff < 0:
        print("weaker")
    else:
        print("same")
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
