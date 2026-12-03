---
id: intro_pfs_practice.strings26
type: code
title: Reading a middle character of a hatchery tag code
teaches: strings
requires: quoting, variables
---

Assign the variable `tag_code` the value `"T6-Brood-02"`. Print the
character at index `3` (counting from `0`) of `tag_code`.

```starter
# your code here
```

```expected
B
```

```tests
assert tag_code == "T6-Brood-02"
```

```solution
tag_code = "T6-Brood-02"
print(tag_code[3])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
