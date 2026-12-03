---
id: intro_pfs_practice.data_cleaning11
type: code
title: Replacing a sentinel value in place in a conductivity log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
A conductivity probe records `5` readings, logging `-999` whenever it
fails to take a real measurement: `[420.0, -999, 410.5, -999, 415.0]`.
Import `numpy` under its conventional alias `np`. Assign `conductivity`
the array built from that list. Replace every `-999` entry with `0`, in
place, with no explicit loop, then print `conductivity`.

```starter
# your code here
```

```expected
[420.    0.  410.5   0.  415. ]
```

```solution
import numpy as np

conductivity = np.array([420.0, -999, 410.5, -999, 415.0])
conductivity[conductivity == -999] = 0
print(conductivity)
```
