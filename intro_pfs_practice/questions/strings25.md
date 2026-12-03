---
id: intro_pfs_practice.strings25
type: code
title: Extracting a hatchery tank prefix from a tag code
teaches: strings
requires: quoting, variables
---

Assign the variable `tag_code` the value `"T6-Brood-02"`. Print
the first two characters of `tag_code` using slicing.

```starter
# your code here
```

```expected
T6
```

```tests
assert tag_code == "T6-Brood-02"
```

```solution
tag_code = "T6-Brood-02"
print(tag_code[:2])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
