---
id: intro_pfs_practice.file_io_text5
type: code
title: Writing one antenna-gain reading per line, then reading them back
teaches: file_io_text
requires: strings, for_loops_basic, string_methods
---
Assign `gains` the list `["5.1", "6.4", "5.8"]`. Using `with open(...)
as f:`, open a file named `"antenna_gains.txt"` for writing, and write
each reading on its own line (add `"\n"` after each one). Then, using a
second `with open(...) as f:`, open `"antenna_gains.txt"` for reading,
loop over the file's lines, and print each one without its trailing
newline.

```starter
# your code here
```

```expected
5.1
6.4
5.8
```

```solution
gains = ['5.1', '6.4', '5.8']
with open("antenna_gains.txt", "w") as f:
    for r in gains:
        f.write(r + "\n")

with open("antenna_gains.txt") as f:
    for line in f:
        print(line.strip())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
