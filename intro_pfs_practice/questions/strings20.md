---
id: intro_pfs_practice.strings20
type: code
title: Counting characters after combining two well labels
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `prefix` the value `"Well-"` and the variable
`suffix` the value `"88"`. Print the number of characters in
`prefix + suffix` using `len()`.

```starter
# your code here
```

```expected
7
```

```tests
assert prefix == "Well-"
assert suffix == "88"
```

```solution
prefix = "Well-"
suffix = "88"
print(len(prefix + suffix))
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
