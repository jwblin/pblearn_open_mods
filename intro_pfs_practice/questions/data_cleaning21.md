---
id: intro_pfs_practice.data_cleaning21
type: code
title: Filling a logged sentinel value with the mean in a pH log
teaches: data_cleaning
requires: file_io_csv, numpy_1d_vectorized_indexing, type_conversion
---
A sensor logs its readings to a CSV file, using `-999` to mark a failed
measurement. Using `with`, write `"6.5,-999,7.0,-999,6.8\n"` to a file
named `"ph_log.csv"`. Import `numpy` under its conventional alias `np`.
Read `"ph_log.csv"` back and assign `ph_log` the 1-D array of floats it
contains. Replace every `-999` entry with the mean of the other (valid)
readings, in place, with no explicit loop, then print `ph_log`.

```starter
# your code here
```

```expected
[6.5        6.76666667 7.         6.76666667 6.8       ]
```

```solution
import numpy as np

with open("ph_log.csv", "w") as f:
    f.write("6.5,-999,7.0,-999,6.8\n")

with open("ph_log.csv") as f:
    line = f.readline()

parts = line.strip().split(",")
values = []
for p in parts:
    values.append(float(p))

ph_log = np.array(values)
valid_mask = ph_log != -999
mean_valid = ph_log[valid_mask].mean()
ph_log[~valid_mask] = mean_valid
print(ph_log)
```
