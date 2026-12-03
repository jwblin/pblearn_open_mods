---
id: intro_pfs_practice.file_io_text16
type: code
title: Appending to a greenhouse log with explicit open/close
teaches: file_io_text
requires: strings
---
Without using `with`, assign `f` the result of
`open("greenhouse_log.txt", "w")`, write "Vented at noon\n" to it, and
call `f.close()`. Then assign `f` the result of
`open("greenhouse_log.txt", "a")`, write "Watered at dusk\n" to it
without erasing what's already there, and call `f.close()`. Finally,
assign `f` the result of `open("greenhouse_log.txt")`, print its full
contents, and call `f.close()`.

```starter
# your code here
```

```expected
Vented at noon
Watered at dusk
```

```solution
f = open("greenhouse_log.txt", "w")
f.write("Vented at noon\n")
f.close()

f = open("greenhouse_log.txt", "a")
f.write("Watered at dusk\n")
f.close()

f = open("greenhouse_log.txt")
print(f.read())
f.close()
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
