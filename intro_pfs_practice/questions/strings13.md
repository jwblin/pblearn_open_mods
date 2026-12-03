---
id: intro_pfs_practice.strings13
type: code
title: Reading the first character of a batch code
teaches: strings
requires: quoting, variables
---

Assign the variable `batch_code` the value `"K2-Gamma"`. Print the
first character of `batch_code` using indexing.

```starter
# your code here
```

```expected
K
```

```tests
assert batch_code == "K2-Gamma"
```

```solution
batch_code = "K2-Gamma"
print(batch_code[0])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
