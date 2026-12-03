---
id: intro_pfs_practice.strings50
type: code
title: Counting characters after combining two rack labels
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `prefix` the value `"Rack-"` and the variable
`suffix` the value `"9"`. Print the number of characters in
`prefix + suffix` using `len()`.

```starter
# your code here
```

```expected
6
```

```tests
assert prefix == "Rack-"
assert suffix == "9"
```

```solution
prefix = "Rack-"
suffix = "9"
print(len(prefix + suffix))
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
