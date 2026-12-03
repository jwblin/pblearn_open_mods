---
id: intro_pfs_practice.quoting13
type: code
title: Printing a multi-line dive log
teaches: quoting
requires: output
---

Using a single triple-quoted string, print the following three lines
exactly as shown:

```
Dive Log
Max depth: 28 m
Bottom time: 41 min
```

```starter
# your code here
```

```expected
Dive Log
Max depth: 28 m
Bottom time: 41 min
```

```solution
print("""Dive Log
Max depth: 28 m
Bottom time: 41 min""")
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
