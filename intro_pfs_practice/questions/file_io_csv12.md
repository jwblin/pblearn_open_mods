---
id: intro_pfs_practice.file_io_csv12
type: code
title: Skipping a header row to extract a magnitude column
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A seismic catalog logs three columns per line: event, depth, and
magnitude. Using `with`, write these four lines to a file named
`"quakes.csv"`: `"event,depth,magnitude\n"`, `"1,12,3.1\n"`,
`"2,45,4.2\n"`, and `"3,8,2.8\n"`. Import `numpy` under its conventional
alias `np`. Read `"quakes.csv"` back with `f.readlines()`, then slice
off the header with `lines[1:]`, assigning the result `data_lines`.
Build a list, `values`, by `.strip()`-ing and `.split(",")`-ing each
line of `data_lines` into `parts`, then converting `parts[2]` (the
magnitude column) to a `float`. Assign `magnitude` the array
`np.array(values)` and print it.

```starter
# your code here
```

```expected
[3.1 4.2 2.8]
```

```solution
import numpy as np

with open("quakes.csv", "w") as f:
    f.write("event,depth,magnitude\n")
    f.write("1,12,3.1\n")
    f.write("2,45,4.2\n")
    f.write("3,8,2.8\n")

with open("quakes.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[2]))

magnitude = np.array(values)
print(magnitude)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
