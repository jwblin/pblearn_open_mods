---
id: intro_pfs_practice.strings37
type: code
title: Reading the second-to-last character of a reactor label
teaches: strings
requires: quoting, variables
---

Assign the variable `label` the value `"Coolant15"`. Print the
second-to-last character of `label` using a negative index.

```starter
# your code here
```

```expected
1
```

```tests
assert label == "Coolant15"
```

```solution
label = "Coolant15"
print(label[-2])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
