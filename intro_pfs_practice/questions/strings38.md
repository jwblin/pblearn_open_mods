---
id: intro_pfs_practice.strings38
type: code
title: Finding the last character of a weld code using its length
teaches: strings
requires: quoting, variables
---

Assign the variable `code` the value `"Weld-44"`. Using
`len(code)`, print the last character of `code` by indexing with a
*positive* index (not `-1`).

```starter
# your code here
```

```expected
4
```

```tests
assert code == "Weld-44"
```

```solution
code = "Weld-44"
print(code[len(code) - 1])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
