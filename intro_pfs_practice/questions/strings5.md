---
id: intro_pfs_practice.strings5
type: code
title: Extracting a well prefix from a drilling code
teaches: strings
requires: quoting, variables
---

Assign the variable `well_code` the value `"W4-North-12"`. Print
the first two characters of `well_code` using slicing.

```starter
# your code here
```

```expected
W4
```

```tests
assert well_code == "W4-North-12"
```

```solution
well_code = "W4-North-12"
print(well_code[:2])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
