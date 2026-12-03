---
id: intro_pfs_practice.file_io_csv30
type: code
title: Labeling dose values and writing them back with writelines()
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A pharmacology log records three dose readings. Using `with`, write
`"10.0\n20.0\n30.0\n"` to a file named `"dose_vals.csv"`. Import `numpy`
under its conventional alias `np`. Read `"dose_vals.csv"` back with
`f.readlines()`, building `values` by converting each `.strip()`'d line
to a `float`, and assign `dose` the array `np.array(values)`. Build a
list, `out_lines`: for each entry `v` of `dose`, append the string
`str(v) + " mg\\n"` (the value followed by a space, `"mg"`, and a
newline). Without using `with`, assign `f` the result of
`open("dose_labeled.csv", "w")`, write every entry of `out_lines` in one
call using `f.writelines(out_lines)`, and call `f.close()`. Finally,
open `"dose_labeled.csv"` for reading and print its contents.

```starter
# your code here
```

```expected
10.0 mg
20.0 mg
30.0 mg
```

```solution
import numpy as np

with open("dose_vals.csv", "w") as f:
    f.write("10.0\n20.0\n30.0\n")

with open("dose_vals.csv") as f:
    lines = f.readlines()

values = []
for line in lines:
    values.append(float(line.strip()))

dose = np.array(values)

out_lines = []
for v in dose:
    out_lines.append(str(v) + " mg\n")

f = open("dose_labeled.csv", "w")
f.writelines(out_lines)
f.close()

with open("dose_labeled.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
