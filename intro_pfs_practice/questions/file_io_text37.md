---
id: intro_pfs_practice.file_io_text37
type: code
title: Extracting keys from "key: value" sensor-config lines
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write three lines to a file named "sensor_config.txt":
"gain: 10\n", "offset: 0.5\n", and "filter: lowpass\n" (each line is a
`"key: value"` pair). Read "sensor_config.txt" back, and build a new
list, `keys`, holding just the key from each line. Combine `keys` into a
single string, `summary`, with `", "` between entries, and write
`summary` (with no trailing newline) to a new file, "sensor_keys.txt".
Read that file back and print its contents.

```starter
# your code here
```

```expected
gain, offset, filter
```

```solution
with open("sensor_config.txt", "w") as f:
    f.write("gain: 10\n")
    f.write("offset: 0.5\n")
    f.write("filter: lowpass\n")

with open("sensor_config.txt") as f:
    lines = f.readlines()

keys = []
for line in lines:
    parts = line.strip().split(": ")
    keys.append(parts[0])

summary = ", ".join(keys)

with open("sensor_keys.txt", "w") as f:
    f.write(summary)

with open("sensor_keys.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
