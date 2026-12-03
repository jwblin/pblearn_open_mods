---
id: intro_pfs_practice.file_io_text3
type: code
title: Writing a field note to a file, then reading it back
teaches: file_io_text
requires: strings
---
Using `with open(...) as f:`, open a file named "field_note.txt" for
writing and write the string "Core sample collected" to it. Then, using
a second `with open(...) as f:`, open "field_note.txt" for reading and
print its contents.

```starter
# your code here
```

```expected
Core sample collected
```

```solution
with open("field_note.txt", "w") as f:
    f.write("Core sample collected")

with open("field_note.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
