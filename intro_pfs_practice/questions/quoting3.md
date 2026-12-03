---
id: intro_pfs_practice.quoting3
type: code
title: Printing a multi-line sample log
teaches: quoting
requires: output
---

Using a single triple-quoted string, print the following three lines
exactly as shown:

```
Sample Log
Collected: 12 cores
Stored: freezer B
```

```starter
# your code here
```

```expected
Sample Log
Collected: 12 cores
Stored: freezer B
```

```solution
print("""Sample Log
Collected: 12 cores
Stored: freezer B""")
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
