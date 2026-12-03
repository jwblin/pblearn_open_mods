---
id: intro_pfs_practice.file_io_text33
type: code
title: Reformatting comma-separated well records
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Using `with`, write two lines to a file named "wells.txt":
"W1,monitoring\n" and "W2,injection\n" (each line pairs a sensor id with
its role). Read "wells.txt" back, and from each id/role pair build a new
list, `formatted`, of strings shaped `"<role> -> <id>"`. Combine
`formatted` into one newline-separated block of text (plus a trailing
newline) and write it to a new file, "wells_formatted.txt". Read that
file back and print its contents.

```starter
# your code here
```

```expected
monitoring -> W1
injection -> W2
```

```solution
with open("wells.txt", "w") as f:
    f.write("W1,monitoring\n")
    f.write("W2,injection\n")

with open("wells.txt") as f:
    lines = f.readlines()

formatted = []
for line in lines:
    parts = line.strip().split(",")
    sensor_id = parts[0]
    role = parts[1]
    formatted.append(role + " -> " + sensor_id)

with open("wells_formatted.txt", "w") as f:
    f.write("\n".join(formatted) + "\n")

with open("wells_formatted.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
