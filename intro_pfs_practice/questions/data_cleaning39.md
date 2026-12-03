---
id: intro_pfs_practice.data_cleaning39
type: code
title: Filling a logged sentinel value with a manually-accumulated mean in a pH log
teaches: data_cleaning
requires: file_io_csv, numpy_1d_indexing, type_conversion
---
A sensor logs its readings to a CSV file, using `-999` to mark a failed
measurement. Using `with`, write `"6.5,-999,7.0,-999,6.8\n"` to a file
named `"ph_mean.csv"`. Import `numpy` under its conventional alias `np`.
Read `"ph_mean.csv"` back and assign `ph_mean` the 1-D array of floats
it contains. Using `for` loops (not a boolean mask this time), replace
every `-999` entry with the mean of the other (valid) readings, then
print `ph_mean`.

```starter
# your code here
```

```expected
[6.5        6.76666667 7.         6.76666667 6.8       ]
```

```solution
import numpy as np

with open("ph_mean.csv", "w") as f:
    f.write("6.5,-999,7.0,-999,6.8\n")

with open("ph_mean.csv") as f:
    line = f.readline()

parts = line.strip().split(",")
values = []
for p in parts:
    values.append(float(p))

ph_mean = np.array(values)

total = 0.0
valid_count = 0
for i in range(len(ph_mean)):
    if ph_mean[i] != -999:
        total += ph_mean[i]
        valid_count += 1

mean_valid = total / valid_count

for i in range(len(ph_mean)):
    if ph_mean[i] == -999:
        ph_mean[i] = mean_valid

print(ph_mean)
```
