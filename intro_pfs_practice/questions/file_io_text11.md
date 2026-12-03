---
id: intro_pfs_practice.file_io_text11
type: code
title: Writing and reading a reactor-status note with explicit open/close
teaches: file_io_text
requires: strings
---
Without using `with`, assign `f` the result of
`open("reactor_status.txt", "w")`, write the string "Reactor at steady
state" to it, then call `f.close()`. Then assign `f` the result of
`open("reactor_status.txt")`, print its contents, and call `f.close()`
again.

```starter
# your code here
```

```expected
Reactor at steady state
```

```solution
f = open("reactor_status.txt", "w")
f.write("Reactor at steady state")
f.close()

f = open("reactor_status.txt")
print(f.read())
f.close()
```

```learn_more
For more information on reading and writing text files, see
Chapter 9 in Lin et al. (2022), *An Introduction to Python
Programming for Scientists and Engineers.*
```
