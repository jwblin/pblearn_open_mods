---
id: intro_pfs_practice.file_io_text7
type: code
title: Appending a second entry to a maintenance log
teaches: file_io_text
requires: strings
---
Using `with open(...) as f:`, open a file named "maint_log.txt" for
writing and write "Checked oil level\n" to it. Then, using a second
`with open(...) as f:`, open "maint_log.txt" again, this time in append
mode (`"a"`), and write "Replaced air filter\n" to it without erasing
what's already there. Finally, open "maint_log.txt" for reading and
print its full contents.

```starter
# your code here
```

```expected
Checked oil level
Replaced air filter
```

```solution
with open("maint_log.txt", "w") as f:
    f.write("Checked oil level\n")

with open("maint_log.txt", "a") as f:
    f.write("Replaced air filter\n")

with open("maint_log.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
