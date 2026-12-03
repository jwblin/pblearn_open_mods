---
id: intro_pfs_practice.numpy_1d_indexing42
type: code
title: Counting rises, drops and ties in a coral-bleaching index
teaches: numpy_1d_indexing
requires: numpy_1d_arrays, for_loops_basic, conditionals
---
A marine biologist records a coral-bleaching index across `5` reef surveys:
`[2.0, 3.5, 3.5, 5.0, 4.0]`. Import `numpy` under its conventional alias `np`.
Assign `bleaching` the array built from that list. Using a for loop, compare
each survey's index to the next. Count how many times the index increased, how
many times it decreased, and how many times it stayed the same, then print the
three counts -- increases, decreases, ties -- in that order, on one line.

```starter
# your code here
```

```expected
2 1 1
```

```solution
import numpy as np

bleaching = np.array([2.0, 3.5, 3.5, 5.0, 4.0])
increases = 0
decreases = 0
ties = 0
for i in range(len(bleaching) - 1):
    if bleaching[i + 1] > bleaching[i]:
        increases += 1
    elif bleaching[i + 1] < bleaching[i]:
        decreases += 1
    else:
        ties += 1
print(increases, decreases, ties)
```

```learn_more
For more information on accessing elements in NumPy arrays, see
Sections 5.2.6, 6.2.1, and 6.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
