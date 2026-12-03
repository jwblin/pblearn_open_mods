---
id: intro_pfs_practice.strings28
type: code
title: Finding the last character of a dive code using its length
teaches: strings
requires: quoting, variables
---

Assign the variable `code` the value `"Dive-31"`. Using
`len(code)`, print the last character of `code` by indexing with a
*positive* index (not `-1`).

```starter
# your code here
```

```expected
1
```

```tests
assert code == "Dive-31"
```

```solution
code = "Dive-31"
print(code[len(code) - 1])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
