---
id: intro_pfs_practice.file_io_text9
type: code
title: Appending a second entry to an observation log
teaches: file_io_text
requires: strings
---
Using `with open(...) as f:`, open a file named "obs_log.txt" for
writing and write "Clear skies at dusk\n" to it. Then, using a second
`with open(...) as f:`, open "obs_log.txt" again, this time in append
mode (`"a"`), and write "Transit began at 22:14\n" to it without erasing
what's already there. Finally, open "obs_log.txt" for reading and print
its full contents.

```starter
# your code here
```

```expected
Clear skies at dusk
Transit began at 22:14
```

```solution
with open("obs_log.txt", "w") as f:
    f.write("Clear skies at dusk\n")

with open("obs_log.txt", "a") as f:
    f.write("Transit began at 22:14\n")

with open("obs_log.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
