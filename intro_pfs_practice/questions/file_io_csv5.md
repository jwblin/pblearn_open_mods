---
id: intro_pfs_practice.file_io_csv5
type: code
title: Reading one value per line of weld strength into an array
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A weld test records three strength readings, one per line, in a CSV
file. Using `with`, write `"210\n245\n268\n"` to a file named
`"welds.csv"`. Import `numpy` under its conventional alias `np`. Read
`"welds.csv"` back with `f.readlines()`. Build a list, `values`, by
`.strip()`-ing each line and converting it to a `float`. Assign
`strength` the array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[210. 245. 268.]
```

```solution
import numpy as np

with open("welds.csv", "w") as f:
    f.write("210\n245\n268\n")

with open("welds.csv") as f:
    lines = f.readlines()

values = []
for line in lines:
    values.append(float(line.strip()))

strength = np.array(values)
print(strength)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
