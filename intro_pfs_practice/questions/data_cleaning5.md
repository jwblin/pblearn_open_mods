---
id: intro_pfs_practice.data_cleaning5
type: code
title: Counting missing readings marked by a sentinel in a flow-rate log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
A flow meter records `5` readings, logging `-999` whenever it fails to
take a real measurement: `[2.1, 1.8, -999, 2.4, -999]`. Import `numpy`
under its conventional alias `np`. Assign `flow` the array built from
that list. Print how many entries equal `-999`, with no explicit loop.

```starter
# your code here
```

```expected
2
```

```solution
import numpy as np

flow = np.array([2.1, 1.8, -999, 2.4, -999])
mask = flow == -999
print(mask.sum())
```
