---
id: intro_pfs_practice.file_io_text2
type: code
title: Writing a flight-log entry to a file, then reading it back
teaches: file_io_text
requires: strings
---
Using `with open(...) as f:`, open a file named "flight_log.txt" for
writing and write the string "Engine start nominal" to it. Then, using a
second `with open(...) as f:`, open "flight_log.txt" for reading and
print its contents.

```starter
# your code here
```

```expected
Engine start nominal
```

```solution
with open("flight_log.txt", "w") as f:
    f.write("Engine start nominal")

with open("flight_log.txt") as f:
    print(f.read())
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
