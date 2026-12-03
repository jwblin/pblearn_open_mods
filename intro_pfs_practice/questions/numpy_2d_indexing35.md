---
id: intro_pfs_practice.numpy_2d_indexing35
type: code
title: Counting turbid lake readings above a threshold with a loop
teaches: numpy_2d_indexing
requires: numpy_2d_arrays, for_nested_loops, conditionals
---
A limnologist records lake turbidity (in NTU) from `3` sampling sites,
each checked at `3` points in the season: `[[8, 15, 5], [20, 9, 12], [6,
18, 10]]`. Import `numpy` under its conventional alias `np`. Assign
`turbidity_grid` the array built from that nested list. Using a nested
for loop, count how many readings in the grid are above `10`, and print
that count.

```starter
# your code here
```

```expected
4
```

```solution
import numpy as np

turbidity_grid = np.array([[8, 15, 5], [20, 9, 12], [6, 18, 10]])
count = 0
for i in range(len(turbidity_grid)):
    for j in range(len(turbidity_grid[i])):
        if turbidity_grid[i, j] > 10:
            count += 1
print(count)
```

```learn_more
For more information on two-dimensional NumPy array indexing,
see Sections 7.2.1-7.2.3 and 7.2.5 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
