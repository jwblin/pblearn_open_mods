---
id: intro_pfs_practice.data_cleaning18
type: code
title: Zeroing out-of-range dose readings in a CSV-loaded log
teaches: data_cleaning
requires: file_io_csv, numpy_1d_vectorized_indexing, type_conversion
---
Radiation dose can never physically read below `0`; a negative reading
means the sensor glitched, not a real measurement. Using `with`, write
`"2.5,-1.0,3.0,-0.5,2.0\n"` to a file named `"dose_log.csv"`. Import
`numpy` under its conventional alias `np`. Read `"dose_log.csv"` back
and assign `dose_log` the 1-D array of floats it contains. Replace every
negative entry with `0`, in place, with no explicit loop, then print
`dose_log`.

```starter
# your code here
```

```expected
[2.5 0.  3.  0.  2. ]
```

```solution
import numpy as np

with open("dose_log.csv", "w") as f:
    f.write("2.5,-1.0,3.0,-0.5,2.0\n")

with open("dose_log.csv") as f:
    line = f.readline()

parts = line.strip().split(",")
values = []
for p in parts:
    values.append(float(p))

dose_log = np.array(values)
dose_log[dose_log < 0] = 0
print(dose_log)
```
