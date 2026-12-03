---
id: intro_pfs_practice.file_io_csv8
type: code
title: Skipping a header row to extract reactor yield readings
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A CSV file's first line names its columns, a convention real instrument
data almost always follows. Using `with`, write these four lines to a
file named `"reactor.csv"`: `"batch,yield\n"`, `"1,70\n"`, `"2,72\n"`,
and `"3,68\n"`. Import `numpy` under its conventional alias `np`. Read
`"reactor.csv"` back with `f.readlines()`, then slice off the header
with `lines[1:]`, assigning the result `data_lines`. Build a list,
`values`, by `.strip()`-ing and `.split(",")`-ing each line of
`data_lines` into `parts`, then converting `parts[1]` (the yield column)
to a `float`. Assign `yield_pct` the array `np.array(values)` and print
it.

```starter
# your code here
```

```expected
[70. 72. 68.]
```

```solution
import numpy as np

with open("reactor.csv", "w") as f:
    f.write("batch,yield\n")
    f.write("1,70\n")
    f.write("2,72\n")
    f.write("3,68\n")

with open("reactor.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[1]))

yield_pct = np.array(values)
print(yield_pct)
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
