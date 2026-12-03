---
id: intro_pfs_practice.strings45
type: code
title: Extracting a pipeline section prefix from a tag code
teaches: strings
requires: quoting, variables
---

Assign the variable `tag_code` the value `"P9-East-14"`. Print the
first two characters of `tag_code` using slicing.

```starter
# your code here
```

```expected
P9
```

```tests
assert tag_code == "P9-East-14"
```

```solution
tag_code = "P9-East-14"
print(tag_code[:2])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
