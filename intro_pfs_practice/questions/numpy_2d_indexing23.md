---
id: intro_pfs_practice.numpy_2d_indexing23
type: code
title: Looping over every colony-count reading
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops
---
A microbiologist counts bacterial colonies on `2` petri dishes across
`3` dilution levels each, arranging counts one row per dish and one
column per dilution: `[[220, 48, 9], [195, 40, 7]]`. Import `numpy`
under its conventional alias `np`. Assign `colony_count` the array built
from that nested list. Using a nested for loop, print every reading
along with its row and column numbers, both starting at `0`, in the form
`row I col J : VALUE`.

```starter
# your code here
```

```expected
row 0 col 0 : 220
row 0 col 1 : 48
row 0 col 2 : 9
row 1 col 0 : 195
row 1 col 1 : 40
row 1 col 2 : 7
```

```solution
import numpy as np

colony_count = np.array([[220, 48, 9], [195, 40, 7]])
for i in range(len(colony_count)):
    for j in range(len(colony_count[i])):
        print("row", i, "col", j, ":", colony_count[i, j])
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
