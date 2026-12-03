---
id: intro_pfs_practice.data_cleaning8
type: code
title: Selecting only the valid readings from a bone-density log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
A densitometer logs a reading of `-999` whenever it fails to take a real
measurement, over `5` readings: `[1.1, -999, 1.3, 1.0, -999]`. Import
`numpy` under its conventional alias `np`. Assign `bone_density` the
array built from that list. Print only the entries that aren't the
sentinel value `-999`, with no explicit loop.

```starter
# your code here
```

```expected
[1.1 1.3 1. ]
```

```solution
import numpy as np

bone_density = np.array([1.1, -999, 1.3, 1.0, -999])
valid = bone_density[bone_density != -999]
print(valid)
```
