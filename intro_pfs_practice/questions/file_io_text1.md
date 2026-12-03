---
id: intro_pfs_practice.file_io_text1
type: code
title: Writing a status note to a file, then reading it back
teaches: file_io_text
requires: strings
---
Using `with open(...) as f:`, open a file named "status.txt" for writing
and write the string "Furnace at setpoint" to it. Then, using a second
`with open(...) as f:`, open "status.txt" for reading and print its
contents.

```starter
# your code here
```

```expected
Furnace at setpoint
```

```solution
with open("status.txt", "w") as f:
    f.write("Furnace at setpoint")

with open("status.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
