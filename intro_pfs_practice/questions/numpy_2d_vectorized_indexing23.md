---
id: intro_pfs_practice.numpy_2d_vectorized_indexing23
type: code
title: Clamping a robot arm's joint angles across a command grid
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
---
A robotics engineer logs the commanded angle (in degrees) for `9` joint
readings arranged in a `3`-row, `3`-column command grid, where a faulty
command occasionally exceeds the mechanical limit: `[[45, 95, 60], [110,
80, 50], [100, 70, 90]]`. Import `numpy` under its conventional alias
`np`. Assign `joint_angle` the array built from that nested list. Cap
every entry above `90` up to `90`, in place, with no explicit loop, then
print `joint_angle`.

```starter
# your code here
```

```expected
[[45 90 60]
 [90 80 50]
 [90 70 90]]
```

```solution
import numpy as np

joint_angle = np.array([[45, 95, 60], [110, 80, 50], [100, 70, 90]])
joint_angle[joint_angle > 90] = 90
print(joint_angle)
```

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
