---
id: intro_pfs_practice.file_io_csv1
type: code
title: Reading one comma-separated row of soil-pH readings
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A field kit records four soil-pH readings on a single line of a CSV
file. Using `with`, write the string `"6.2,6.5,6.8,6.1\n"` to a file
named `"soil_ph.csv"`. Import `numpy` under its conventional alias `np`.
Read `"soil_ph.csv"` back with `f.readline()` (one line is all there
is), `.strip()` it and `.split(",")` it into `parts`. Build a list,
`values`, by converting each entry of `parts` to a `float`. Assign `ph`
the array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[6.2 6.5 6.8 6.1]
```

```solution
import numpy as np

with open("soil_ph.csv", "w") as f:
    f.write("6.2,6.5,6.8,6.1\n")

with open("soil_ph.csv") as f:
    line = f.readline()

parts = line.strip().split(",")
values = []
for p in parts:
    values.append(float(p))

ph = np.array(values)
print(ph)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
