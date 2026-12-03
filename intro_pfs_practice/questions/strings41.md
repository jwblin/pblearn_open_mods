---
id: intro_pfs_practice.strings41
type: code
title: Combining a wind farm turbine label and code
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `label` the value `"Turbine "` and the
variable `code` the value `"14W"`. Print the result of
concatenating `label` and `code` (using `+`).

```starter
# your code here
```

```expected
Turbine 14W
```

```tests
assert label == "Turbine "
assert code == "14W"
```

```solution
label = "Turbine "
code = "14W"
print(label + code)
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
