---
id: intro_pfs_practice.strings6
type: code
title: Reading a middle character of a drilling code
teaches: strings
requires: quoting, variables
---

Assign the variable `well_code` the value `"W4-North-12"`. Print
the character at index `3` (counting from `0`) of `well_code`.

```starter
# your code here
```

```expected
N
```

```tests
assert well_code == "W4-North-12"
```

```solution
well_code = "W4-North-12"
print(well_code[3])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
