---
id: intro_pfs_practice.data_cleaning19
type: code
title: Filling a logged sentinel value with the mean in a salinity log
teaches: data_cleaning
requires: file_io_csv, numpy_1d_vectorized_indexing, type_conversion
---
A sensor logs its readings to a CSV file, using `-999` to mark a failed
measurement. Using `with`, write `"34.5,-999,33.0,-999,35.5\n"` to a
file named `"salinity.csv"`. Import `numpy` under its conventional alias
`np`. Read `"salinity.csv"` back and assign `salinity` the 1-D array of
floats it contains. Replace every `-999` entry with the mean of the
other (valid) readings, in place, with no explicit loop, then print
`salinity`.

```starter
# your code here
```

```expected
[34.5        34.33333333 33.         34.33333333 35.5       ]
```

```solution
import numpy as np

with open("salinity.csv", "w") as f:
    f.write("34.5,-999,33.0,-999,35.5\n")

with open("salinity.csv") as f:
    line = f.readline()

parts = line.strip().split(",")
values = []
for p in parts:
    values.append(float(p))

salinity = np.array(values)
valid_mask = salinity != -999
mean_valid = salinity[valid_mask].mean()
salinity[~valid_mask] = mean_valid
print(salinity)
```
