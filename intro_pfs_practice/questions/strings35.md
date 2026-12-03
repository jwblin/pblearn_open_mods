---
id: intro_pfs_practice.strings35
type: code
title: Extracting a glacier survey prefix from a tag code
teaches: strings
requires: quoting, variables
---

Assign the variable `tag_code` the value `"G5-Basin-19"`. Print the
first two characters of `tag_code` using slicing.

```starter
# your code here
```

```expected
G5
```

```tests
assert tag_code == "G5-Basin-19"
```

```solution
tag_code = "G5-Basin-19"
print(tag_code[:2])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
