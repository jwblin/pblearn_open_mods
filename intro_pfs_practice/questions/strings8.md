---
id: intro_pfs_practice.strings8
type: code
title: Finding the last character of a trial code using its length
teaches: strings
requires: quoting, variables
---

Assign the variable `code` the value `"Trial-19"`. Using
`len(code)`, print the last character of `code` by indexing with a
*positive* index (not `-1`).

```starter
# your code here
```

```expected
9
```

```tests
assert code == "Trial-19"
```

```solution
code = "Trial-19"
print(code[len(code) - 1])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
