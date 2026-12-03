---
id: intro_pfs_practice.file_io_csv36
type: code
title: Writing a header plus a dose column in one writelines() call
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A pharmacology trial records a subject id alongside its dose. Using
`with`, write `"id,dose\n1,10\n2,20\n3,30\n"` to a file named
`"dose_full.csv"`. Import `numpy` under its conventional alias `np`.
Read `"dose_full.csv"` back with `f.readlines()`, then slice off the
header with `lines[1:]`, assigning the result `data_lines`. Build a
list, `values`, by `.strip()`-ing and `.split(",")`-ing each line of
`data_lines` into `parts`, then converting `parts[1]` to a `float`.
Assign `dose_array` the array `np.array(values)`. Build a list,
`new_lines`, that starts as `["dose\n"]`; for each entry `v` of
`dose_array`, append the string `str(v) + "\n"`. Without using `with`,
assign `f` the result of `open("dose_only.csv", "w")`, write every entry
of `new_lines` in one call using `f.writelines(new_lines)`, and call
`f.close()`. Finally, open `"dose_only.csv"` for reading and print its
contents.

```starter
# your code here
```

```expected
dose
10.0
20.0
30.0
```

```solution
import numpy as np

with open("dose_full.csv", "w") as f:
    f.write("id,dose\n")
    f.write("1,10\n")
    f.write("2,20\n")
    f.write("3,30\n")

with open("dose_full.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[1]))

dose_array = np.array(values)

new_lines = ["dose\n"]
for v in dose_array:
    new_lines.append(str(v) + "\n")

f = open("dose_only.csv", "w")
f.writelines(new_lines)
f.close()

with open("dose_only.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
