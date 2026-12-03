---
id: intro_pfs_practice.file_io_csv34
type: code
title: Writing a header plus a hardness column in one writelines() call
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A metallurgy lab records a sample id alongside its hardness. Using
`with`, write `"id,hardness\n1,180\n2,210\n3,140\n"` to a file named
`"hardness_full.csv"`. Import `numpy` under its conventional alias `np`.
Read `"hardness_full.csv"` back with `f.readlines()`, then slice off the
header with `lines[1:]`, assigning the result `data_lines`. Build a
list, `values`, by `.strip()`-ing and `.split(",")`-ing each line of
`data_lines` into `parts`, then converting `parts[1]` to a `float`.
Assign `hardness_array` the array `np.array(values)`. Build a list,
`new_lines`, that starts as `["hardness\n"]`; for each entry `v` of
`hardness_array`, append the string `str(v) + "\n"`. Without using
`with`, assign `f` the result of `open("hardness_only.csv", "w")`, write
every entry of `new_lines` in one call using `f.writelines(new_lines)`,
and call `f.close()`. Finally, open `"hardness_only.csv"` for reading
and print its contents.

```starter
# your code here
```

```expected
hardness
180.0
210.0
140.0
```

```solution
import numpy as np

with open("hardness_full.csv", "w") as f:
    f.write("id,hardness\n")
    f.write("1,180\n")
    f.write("2,210\n")
    f.write("3,140\n")

with open("hardness_full.csv") as f:
    lines = f.readlines()

data_lines = lines[1:]

values = []
for line in data_lines:
    parts = line.strip().split(",")
    values.append(float(parts[1]))

hardness_array = np.array(values)

new_lines = ["hardness\n"]
for v in hardness_array:
    new_lines.append(str(v) + "\n")

f = open("hardness_only.csv", "w")
f.writelines(new_lines)
f.close()

with open("hardness_only.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
