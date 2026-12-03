---
id: intro_pfs_practice.file_io_text39
type: code
title: Extracting keys from "key: value" telescope-config lines
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write three lines to a file named "telescope_config.txt":
"exposure: 30\n", "filter: r\n", and "binning: 2\n" (each line is a
`"key: value"` pair). Read "telescope_config.txt" back, and build a new
list, `keys`, holding just the key from each line. Combine `keys` into a
single string, `summary`, with `", "` between entries, and write
`summary` (with no trailing newline) to a new file,
"telescope_keys.txt". Read that file back and print its contents.

```starter
# your code here
```

```expected
exposure, filter, binning
```

```solution
with open("telescope_config.txt", "w") as f:
    f.write("exposure: 30\n")
    f.write("filter: r\n")
    f.write("binning: 2\n")

with open("telescope_config.txt") as f:
    lines = f.readlines()

keys = []
for line in lines:
    parts = line.strip().split(": ")
    keys.append(parts[0])

summary = ", ".join(keys)

with open("telescope_keys.txt", "w") as f:
    f.write(summary)

with open("telescope_keys.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
