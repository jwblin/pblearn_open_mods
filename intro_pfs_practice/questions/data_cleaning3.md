---
id: intro_pfs_practice.data_cleaning3
type: code
title: Counting missing readings marked by a sentinel in a spectrometer log
teaches: data_cleaning
requires: numpy_1d_vectorized_indexing
---
A spectrometer records `5` readings, logging `-999` whenever it fails to
take a real measurement: `[0.21, -999, 0.35, 0.18, -999]`. Import
`numpy` under its conventional alias `np`. Assign `spectra` the array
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

spectra = np.array([0.21, -999, 0.35, 0.18, -999])
mask = spectra == -999
print(mask.sum())
```
