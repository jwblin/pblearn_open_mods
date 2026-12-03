---
id: intro_pfs_practice.file_io_csv10
type: code
title: Skipping a header row to extract a wind-speed column
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A weather station logs three columns per line: time, wind speed, and
direction. Using `with`, write these four lines to a file named
`"wind.csv"`: `"time,speed,direction\n"`, `"0,5.0,180\n"`,
`"1,8.5,190\n"`, and `"2,12.0,200\n"`. Import `numpy` under its
conventional alias `np`. Read `"wind.csv"` back with `f.readlines()`,
then slice off the header with `lines[1:]`, assigning the result
`data_lines`. Build a list, `values`, by `.strip()`-ing and
`.split(",")`-ing each line of `data_lines` into `parts`, then
converting `parts[1]` (the speed column) to a `float`. Assign `speed`
the array `np.array(values)` and print it.

```starter
# your code here
```

```expected
[ 5.   8.5 12. ]
```

```solution
import numpy as np

with open("wind.csv", "w") as f:
    f.write("time,speed,direction\n")
    f.write("0,5.0,180\n")
    f.write("1,8.5,190\n")
    f.write("2,12.0,200\n")

with open("wind.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[1]))

speed = np.array(values)
print(speed)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
