---
id: intro_pfs_practice.strings40
type: code
title: Counting characters after combining two cask labels
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `prefix` the value `"Cask-"` and the variable
`suffix` the value `"63"`. Print the number of characters in
`prefix + suffix` using `len()`.

```starter
# your code here
```

```expected
7
```

```tests
assert prefix == "Cask-"
assert suffix == "63"
```

```solution
prefix = "Cask-"
suffix = "63"
print(len(prefix + suffix))
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
