---
id: intro_pfs_practice.file_io_csv6
type: code
title: Reading one value per line of canopy cover into an array
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A survey records three canopy-cover readings, one per line, in a CSV
file. Using `with`, write `"20\n35\n55\n"` to a file named
`"canopy.csv"`. Import `numpy` under its conventional alias `np`. Read
`"canopy.csv"` back with `f.readlines()`. Build a list, `values`, by
`.strip()`-ing each line and converting it to a `float`. Assign `canopy`
the array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[20. 35. 55.]
```

```solution
import numpy as np

with open("canopy.csv", "w") as f:
    f.write("20\n35\n55\n")

with open("canopy.csv") as f:
    lines = f.readlines()

values = []
for line in lines:
    values.append(float(line.strip()))

canopy = np.array(values)
print(canopy)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
