---
id: intro_pfs_practice.strings46
type: code
title: Reading a middle character of a pipeline tag code
teaches: strings
requires: quoting, variables
---

Assign the variable `tag_code` the value `"P9-East-14"`. Print the
character at index `3` (counting from `0`) of `tag_code`.

```starter
# your code here
```

```expected
E
```

```tests
assert tag_code == "P9-East-14"
```

```solution
tag_code = "P9-East-14"
print(tag_code[3])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
