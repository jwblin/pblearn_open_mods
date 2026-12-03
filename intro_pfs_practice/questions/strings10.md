---
id: intro_pfs_practice.strings10
type: code
title: Counting characters after combining two tank labels
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `prefix` the value `"Tank-"` and the variable
`suffix` the value `"512"`. Print the number of characters in
`prefix + suffix` using `len()`.

```starter
# your code here
```

```expected
8
```

```tests
assert prefix == "Tank-"
assert suffix == "512"
```

```solution
prefix = "Tank-"
suffix = "512"
print(len(prefix + suffix))
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
