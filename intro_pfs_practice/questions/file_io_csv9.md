---
id: intro_pfs_practice.file_io_csv9
type: code
title: Skipping a header row to extract a pressure column
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A weather station logs three columns per line: time, temperature, and
pressure. Using `with`, write these four lines to a file named
`"pressures.csv"`: `"time,temperature,pressure\n"`, `"0,20.1,101.2\n"`,
`"1,20.5,101.0\n"`, and `"2,21.0,100.8\n"`. Import `numpy` under its
conventional alias `np`. Read `"pressures.csv"` back with
`f.readlines()`, then slice off the header with `lines[1:]`, assigning
the result `data_lines`. Build a list, `values`, by `.strip()`-ing and
`.split(",")`-ing each line of `data_lines` into `parts`, then
converting `parts[2]` (the pressure column) to a `float`. Assign
`pressure` the array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[101.2 101.  100.8]
```

```solution
import numpy as np

with open("pressures.csv", "w") as f:
    f.write("time,temperature,pressure\n")
    f.write("0,20.1,101.2\n")
    f.write("1,20.5,101.0\n")
    f.write("2,21.0,100.8\n")

with open("pressures.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[2]))

pressure = np.array(values)
print(pressure)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
