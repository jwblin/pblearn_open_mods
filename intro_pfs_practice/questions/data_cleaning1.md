---
id: intro_pfs_practice.data_cleaning1
type: code
title: Counting missing turbidity readings marked by a sentinel value
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
A turbidity sensor records `5` readings, logging `-999` whenever it
fails to take a real measurement: `[4.2, -999, 8.5, -999, 6.1]`. Import
`numpy` under its conventional alias `np`. Assign `turbidity` the array
built from that list. Print how many entries equal `-999`, with no
explicit loop.

```starter
# your code here
```

```expected
2
```

```solution
import numpy as np

turbidity = np.array([4.2, -999, 8.5, -999, 6.1])
mask = turbidity == -999
print(mask.sum())
```
