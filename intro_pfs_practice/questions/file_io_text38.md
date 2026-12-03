---
id: intro_pfs_practice.file_io_text38
type: code
title: Extracting keys from "key: value" furnace-config lines
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write two lines to a file named "furnace_config.txt":
"setpoint: 900\n" and "ramp: 5\n" (each line is a `"key: value"` pair).
Read "furnace_config.txt" back, and build a new list, `keys`, holding
just the key from each line. Combine `keys` into a single string,
`summary`, with `", "` between entries, and write `summary` (with no
trailing newline) to a new file, "furnace_keys.txt". Read that file back
and print its contents.

```starter
# your code here
```

```expected
setpoint, ramp
```

```solution
with open("furnace_config.txt", "w") as f:
    f.write("setpoint: 900\n")
    f.write("ramp: 5\n")

with open("furnace_config.txt") as f:
    lines = f.readlines()

keys = []
for line in lines:
    parts = line.strip().split(": ")
    keys.append(parts[0])

summary = ", ".join(keys)

with open("furnace_keys.txt", "w") as f:
    f.write(summary)

with open("furnace_keys.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
