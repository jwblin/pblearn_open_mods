---
id: intro_pfs_practice.file_io_text14
type: code
title: Writing and reading multiple vibration readings without with
teaches: file_io_text
requires: strings, for_loops_basic, string_methods
---
Assign `amps` the list `["0.8", "1.1", "1.5"]`. Without using `with`,
assign `f` the result of `open("vibration.txt", "w")`, write each
reading on its own line (add `"\n"` after each one), then call
`f.close()`. Then assign `f` the result of `open("vibration.txt")`, loop
over its lines printing each one without its trailing newline, and call
`f.close()` again.

```starter
# your code here
```

```expected
0.8
1.1
1.5
```

```solution
amps = ['0.8', '1.1', '1.5']
f = open("vibration.txt", "w")
for r in amps:
    f.write(r + "\n")
f.close()

f = open("vibration.txt")
for line in f:
    print(line.strip())
f.close()
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
