---
id: intro_pfs_practice.file_io_text12
type: code
title: Writing and reading multiple river-stage readings without with
teaches: file_io_text
requires: strings, for_loops_basic, string_methods
---
Assign `stages` the list `["1.2", "1.5", "1.8"]`. Without using `with`,
assign `f` the result of `open("river_stage.txt", "w")`, write each
reading on its own line (add `"\n"` after each one), then call
`f.close()`. Then assign `f` the result of `open("river_stage.txt")`,
loop over its lines printing each one without its trailing newline, and
call `f.close()` again.

```starter
# your code here
```

```expected
1.2
1.5
1.8
```

```solution
stages = ['1.2', '1.5', '1.8']
f = open("river_stage.txt", "w")
for r in stages:
    f.write(r + "\n")
f.close()

f = open("river_stage.txt")
for line in f:
    print(line.strip())
f.close()
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
