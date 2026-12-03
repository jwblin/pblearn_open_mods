---
id: intro_pfs_practice.file_io_text27
type: code
title: Printing each line read by readlines() from an alloy log
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Without using `with`, assign `f` the result of `open("alloy2.txt",
"w")`, write "brittle\nductile\ntough\n" to it, and call `f.close()`.
Then assign `f` the result of `open("alloy2.txt")`, assign `lines` the
result of `f.readlines()`, and call `f.close()`. Finally, loop over
`lines` and print each one without its trailing newline.

```starter
# your code here
```

```expected
brittle
ductile
tough
```

```solution
f = open("alloy2.txt", "w")
f.write("brittle\nductile\ntough\n")
f.close()

f = open("alloy2.txt")
lines = f.readlines()
f.close()

for line in lines:
    print(line.strip())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
