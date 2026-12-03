---
id: intro_pfs_practice.data_cleaning23
type: code
title: Filling a logged sentinel value with the mean in a glucose log
teaches: data_cleaning
requires: file_io_csv, numpy_1d_vectorized_indexing, type_conversion
---
A sensor logs its readings to a CSV file, using `-999` to mark a failed
measurement. Using `with`, write `"95.0,-999,105.0,-999,100.0\n"` to a
file named `"glucose_log.csv"`. Import `numpy` under its conventional
alias `np`. Read `"glucose_log.csv"` back and assign `glucose_log` the
1-D array of floats it contains. Replace every `-999` entry with the
mean of the other (valid) readings, in place, with no explicit loop,
then print `glucose_log`.

```starter
# your code here
```

```expected
[ 95. 100. 105. 100. 100.]
```

```solution
import numpy as np

with open("glucose_log.csv", "w") as f:
    f.write("95.0,-999,105.0,-999,100.0\n")

with open("glucose_log.csv") as f:
    line = f.readline()

parts = line.strip().split(",")
values = []
for p in parts:
    values.append(float(p))

glucose_log = np.array(values)
valid_mask = glucose_log != -999
mean_valid = glucose_log[valid_mask].mean()
glucose_log[~valid_mask] = mean_valid
print(glucose_log)
```
