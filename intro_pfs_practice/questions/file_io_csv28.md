---
id: intro_pfs_practice.file_io_csv28
type: code
title: Labeling pressure values and writing them back with writelines()
teaches: file_io_csv
requires: file_io_text, numpy_1d_arrays, type_conversion
---
A manometer records three pressure readings. Using `with`, write
`"101.2\n100.8\n99.5\n"` to a file named `"pressure_vals.csv"`. Import
`numpy` under its conventional alias `np`. Read `"pressure_vals.csv"`
back with `f.readlines()`, building `values` by converting each
`.strip()`'d line to a `float`, and assign `pressure` the array
`np.array(values)`. Build a list, `out_lines`: for each entry `v` of
`pressure`, append the string `str(v) + " kPa\\n"` (the value followed
by a space, `"kPa"`, and a newline). Without using `with`, assign `f`
the result of `open("pressure_labeled.csv", "w")`, write every entry of
`out_lines` in one call using `f.writelines(out_lines)`, and call
`f.close()`. Finally, open `"pressure_labeled.csv"` for reading and
print its contents.

```starter
# your code here
```

```expected
101.2 kPa
100.8 kPa
99.5 kPa
```

```solution
import numpy as np

with open("pressure_vals.csv", "w") as f:
    f.write("101.2\n100.8\n99.5\n")

with open("pressure_vals.csv") as f:
    lines = f.readlines()

values = []
for line in lines:
    values.append(float(line.strip()))

pressure = np.array(values)

out_lines = []
for v in pressure:
    out_lines.append(str(v) + " kPa\n")

f = open("pressure_labeled.csv", "w")
f.writelines(out_lines)
f.close()

with open("pressure_labeled.csv") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
