---
id: intro_pfs_practice.data_cleaning17
type: code
title: Zeroing out-of-range voltage readings in a CSV-loaded grid
teaches: data_cleaning
requires: file_io_csv, numpy_2d_vectorized_indexing, type_conversion
---
Voltage can never physically read below `0`; a negative reading in the
logged grid means the sensor glitched, not a real measurement. Using
`with`, write `"3,-1,4\n5,4,-1\n"` to a file named `"voltage_grid.csv"`.
Import `numpy` under its conventional alias `np`. Read
`"voltage_grid.csv"` back and assign `voltage_grid` the 2-D array of
floats it contains. Replace every negative entry with `0`, in place,
with no explicit loop, then print `voltage_grid`.

```starter
# your code here
```

```expected
[[3. 0. 4.]
 [5. 4. 0.]]
```

```solution
import numpy as np

with open("voltage_grid.csv", "w") as f:
    f.write("3,-1,4\n5,4,-1\n")

with open("voltage_grid.csv") as f:
    lines = f.readlines()

rows = []
for line in lines:
    parts = line.strip().split(",")
    row = []
    for p in parts:
        row.append(float(p))
    rows.append(row)

voltage_grid = np.array(rows)
voltage_grid[voltage_grid < 0] = 0
print(voltage_grid)
```
