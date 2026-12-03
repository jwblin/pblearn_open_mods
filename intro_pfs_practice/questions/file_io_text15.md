---
id: intro_pfs_practice.file_io_text15
type: code
title: Appending to a calibration log with explicit open/close
teaches: file_io_text
requires: strings
---
Without using `with`, assign `f` the result of `open("calib_log.txt",
"w")`, write "Zeroed balance\n" to it, and call `f.close()`. Then assign
`f` the result of `open("calib_log.txt", "a")`, write "Verified with
standard mass\n" to it without erasing what's already there, and call
`f.close()`. Finally, assign `f` the result of `open("calib_log.txt")`,
print its full contents, and call `f.close()`.

```starter
# your code here
```

```expected
Zeroed balance
Verified with standard mass
```

```solution
f = open("calib_log.txt", "w")
f.write("Zeroed balance\n")
f.close()

f = open("calib_log.txt", "a")
f.write("Verified with standard mass\n")
f.close()

f = open("calib_log.txt")
print(f.read())
f.close()
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
