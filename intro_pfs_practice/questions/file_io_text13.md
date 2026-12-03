---
id: intro_pfs_practice.file_io_text13
type: code
title: Writing and reading multiple torque readings without with
teaches: file_io_text
requires: strings, for_loops_basic, string_methods
---
Assign `torques` the list `["12", "28", "35"]`. Without using `with`,
assign `f` the result of `open("torque.txt", "w")`, write each reading
on its own line (add `"\n"` after each one), then call `f.close()`. Then
assign `f` the result of `open("torque.txt")`, loop over its lines
printing each one without its trailing newline, and call `f.close()`
again.

```starter
# your code here
```

```expected
12
28
35
```

```solution
torques = ['12', '28', '35']
f = open("torque.txt", "w")
for r in torques:
    f.write(r + "\n")
f.close()

f = open("torque.txt")
for line in f:
    print(line.strip())
f.close()
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
