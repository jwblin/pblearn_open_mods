---
id: intro_pfs_practice.file_io_text8
type: code
title: Appending a second entry to a dive log
teaches: file_io_text
requires: strings
---
Using `with open(...) as f:`, open a file named "dive_log.txt" for
writing and write "Descended to 18m\n" to it. Then, using a second `with
open(...) as f:`, open "dive_log.txt" again, this time in append mode
(`"a"`), and write "Ascended at 9m/min\n" to it without erasing what's
already there. Finally, open "dive_log.txt" for reading and print its
full contents.

```starter
# your code here
```

```expected
Descended to 18m
Ascended at 9m/min
```

```solution
with open("dive_log.txt", "w") as f:
    f.write("Descended to 18m\n")

with open("dive_log.txt", "a") as f:
    f.write("Ascended at 9m/min\n")

with open("dive_log.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
