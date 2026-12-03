---
id: intro_pfs_practice.file_io_csv3
type: code
title: Reading one comma-separated row of blood-glucose readings
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A glucometer records four blood-glucose readings on a single line of a
CSV file. Using `with`, write the string `"95,140,70,105\n"` to a file
named `"glucose.csv"`. Import `numpy` under its conventional alias `np`.
Read `"glucose.csv"` back with `f.readline()` (one line is all there
is), `.strip()` it and `.split(",")` it into `parts`. Build a list,
`values`, by converting each entry of `parts` to a `float`. Assign
`glucose` the array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[ 95. 140.  70. 105.]
```

```solution
import numpy as np

with open("glucose.csv", "w") as f:
    f.write("95,140,70,105\n")

with open("glucose.csv") as f:
    line = f.readline()

parts = line.strip().split(",")
values = []
for p in parts:
    values.append(float(p))

glucose = np.array(values)
print(glucose)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
