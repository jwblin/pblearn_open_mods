---
id: intro_pfs_practice.file_io_csv4
type: code
title: Reading one value per line of tremor amplitude into an array
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A seismograph records three tremor-amplitude readings, one per line, in
a CSV file. Using `with`, write `"0.2\n0.5\n1.1\n"` to a file named
`"tremor.csv"`. Import `numpy` under its conventional alias `np`. Read
`"tremor.csv"` back with `f.readlines()`. Build a list, `values`, by
`.strip()`-ing each line and converting it to a `float`. Assign
`amplitude` the array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[0.2 0.5 1.1]
```

```solution
import numpy as np

with open("tremor.csv", "w") as f:
    f.write("0.2\n0.5\n1.1\n")

with open("tremor.csv") as f:
    lines = f.readlines()

values = []
for line in lines:
    values.append(float(line.strip()))

amplitude = np.array(values)
print(amplitude)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
