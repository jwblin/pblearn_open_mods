---
id: intro_pfs_practice.data_cleaning40
type: code
title: Filling a logged sentinel value with a manually-accumulated mean in a dose log
teaches: data_cleaning
requires: file_io_csv, numpy_1d_indexing, type_conversion
---
A sensor logs its readings to a CSV file, using `-999` to mark a failed
measurement. Using `with`, write `"10.0,-999,20.0,-999,15.0\n"` to a
file named `"dose_mean.csv"`. Import `numpy` under its conventional
alias `np`. Read `"dose_mean.csv"` back and assign `dose_mean` the 1-D
array of floats it contains. Using `for` loops (not a boolean mask this
time), replace every `-999` entry with the mean of the other (valid)
readings, then print `dose_mean`.

```starter
# your code here
```

```expected
[10. 15. 20. 15. 15.]
```

```solution
import numpy as np

with open("dose_mean.csv", "w") as f:
    f.write("10.0,-999,20.0,-999,15.0\n")

with open("dose_mean.csv") as f:
    line = f.readline()

parts = line.strip().split(",")
values = []
for p in parts:
    values.append(float(p))

dose_mean = np.array(values)

total = 0.0
valid_count = 0
for i in range(len(dose_mean)):
    if dose_mean[i] != -999:
        total += dose_mean[i]
        valid_count += 1

mean_valid = total / valid_count

for i in range(len(dose_mean)):
    if dose_mean[i] == -999:
        dose_mean[i] = mean_valid

print(dose_mean)
```
