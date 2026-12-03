---
id: intro_pfs_practice.strings48
type: code
title: Finding the last character of a rover code using its length
teaches: strings
requires: quoting, variables
---

Assign the variable `code` the value `"Rover-56"`. Using
`len(code)`, print the last character of `code` by indexing with a
*positive* index (not `-1`).

```starter
# your code here
```

```expected
6
```

```tests
assert code == "Rover-56"
```

```solution
code = "Rover-56"
print(code[len(code) - 1])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
