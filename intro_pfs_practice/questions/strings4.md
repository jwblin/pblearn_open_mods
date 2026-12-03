---
id: intro_pfs_practice.strings4
type: code
title: Reading the last character of a sensor code
teaches: strings
requires: quoting, variables
---

Assign the variable `code` the value `"Humidity03"`. Print the last
character of `code` using a negative index.

```starter
# your code here
```

```expected
3
```

```tests
assert code == "Humidity03"
```

```solution
code = "Humidity03"
print(code[-1])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
