---
id: intro_pfs_practice.file_io_csv7
type: code
title: Skipping a header row to extract alloy hardness readings
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A CSV file's first line names its columns, a convention real instrument
data almost always follows. Using `with`, write these four lines to a
file named `"alloy.csv"`: `"sample,hardness\n"`, `"1,180\n"`,
`"2,210\n"`, and `"3,140\n"`. Import `numpy` under its conventional
alias `np`. Read `"alloy.csv"` back with `f.readlines()`, then slice off
the header with `lines[1:]`, assigning the result `data_lines`. Build a
list, `values`, by `.strip()`-ing and `.split(",")`-ing each line of
`data_lines` into `parts`, then converting `parts[1]` (the hardness
column) to a `float`. Assign `hardness` the array `np.array(values)` and
print it.

```starter
# your code here
```

```expected
[180. 210. 140.]
```

```solution
import numpy as np

with open("alloy.csv", "w") as f:
    f.write("sample,hardness\n")
    f.write("1,180\n")
    f.write("2,210\n")
    f.write("3,140\n")

with open("alloy.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[1]))

hardness = np.array(values)
print(hardness)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
