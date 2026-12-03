---
id: intro_pfs_practice.file_io_csv2
type: code
title: Reading one comma-separated row of antenna-gain readings
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A test bench records four antenna-gain readings on a single line of a
CSV file. Using `with`, write the string `"5.1,6.4,5.8,4.9\n"` to a file
named `"gains.csv"`. Import `numpy` under its conventional alias `np`.
Read `"gains.csv"` back with `f.readline()` (one line is all there is),
`.strip()` it and `.split(",")` it into `parts`. Build a list, `values`,
by converting each entry of `parts` to a `float`. Assign `gains` the
array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[5.1 6.4 5.8 4.9]
```

```solution
import numpy as np

with open("gains.csv", "w") as f:
    f.write("5.1,6.4,5.8,4.9\n")

with open("gains.csv") as f:
    line = f.readline()

parts = line.strip().split(",")
values = []
for p in parts:
    values.append(float(p))

gains = np.array(values)
print(gains)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
