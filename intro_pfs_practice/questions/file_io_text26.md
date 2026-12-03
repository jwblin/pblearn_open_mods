---
id: intro_pfs_practice.file_io_text26
type: code
title: Printing each line read by readlines() from a dosage log
teaches: file_io_text
requires: strings, for_loops_basic, lists, string_methods
---
Without using `with`, assign `f` the result of `open("dosage2.txt",
"w")`, write "low\nmedium\nhigh\n" to it, and call `f.close()`. Then
assign `f` the result of `open("dosage2.txt")`, assign `lines` the
result of `f.readlines()`, and call `f.close()`. Finally, loop over
`lines` and print each one without its trailing newline.

```starter
# your code here
```

```expected
low
medium
high
```

```solution
f = open("dosage2.txt", "w")
f.write("low\nmedium\nhigh\n")
f.close()

f = open("dosage2.txt")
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
