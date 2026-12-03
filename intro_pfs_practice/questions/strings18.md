---
id: intro_pfs_practice.strings18
type: code
title: Finding the last character of a flight code using its length
teaches: strings
requires: quoting, variables
---

Assign the variable `code` the value `"Flight-22"`. Using
`len(code)`, print the last character of `code` by indexing with a
*positive* index (not `-1`).

```starter
# your code here
```

```expected
2
```

```tests
assert code == "Flight-22"
```

```solution
code = "Flight-22"
print(code[len(code) - 1])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
