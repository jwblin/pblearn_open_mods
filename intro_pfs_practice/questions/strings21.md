---
id: intro_pfs_practice.strings21
type: code
title: Combining a satellite label and code
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `label` the value `"Satellite "` and the
variable `code` the value `"9X"`. Print the result of
concatenating `label` and `code` (using `+`).

```starter
# your code here
```

```expected
Satellite 9X
```

```tests
assert label == "Satellite "
assert code == "9X"
```

```solution
label = "Satellite "
code = "9X"
print(label + code)
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
