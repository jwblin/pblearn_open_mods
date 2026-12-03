---
id: intro_pfs_practice.strings30
type: code
title: Counting characters after combining two crate labels
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `prefix` the value `"Crate-"` and the variable
`suffix` the value `"77"`. Print the number of characters in
`prefix + suffix` using `len()`.

```starter
# your code here
```

```expected
8
```

```tests
assert prefix == "Crate-"
assert suffix == "77"
```

```solution
prefix = "Crate-"
suffix = "77"
print(len(prefix + suffix))
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
