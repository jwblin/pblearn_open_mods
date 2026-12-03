---
id: intro_pfs_practice.numpy_1d_vectorized_indexing13
type: code
title: Clamping a robot arm's joint angles to a safe maximum
teaches: numpy_1d_vectorized_indexing
requires: numpy_1d_indexing, numpy_1d_vectorized_ops
---
A robotics engineer logs the commanded angle (in degrees) for a joint
over `5` steps, but a faulty command occasionally exceeds the mechanical
limit: `[45, 95, 60, 110, 80]`. Import `numpy` under its conventional
alias `np`. Assign `joint_angle` the array built from that list. Cap
every reading above `90` degrees down to `90`, in place, with no
explicit loop, then print `joint_angle`.

```starter
# your code here
```

```expected
[45 90 60 90 80]
```

```solution
import numpy as np

joint_angle = np.array([45, 95, 60, 110, 80])
joint_angle[joint_angle > 90] = 90
print(joint_angle)
```

```learn_more
For more information on boolean arrays and indexing using array
syntax, see Sections 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
