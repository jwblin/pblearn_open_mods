---
id: intro_pfs_practice.strings12
type: code
title: Combining a greenhouse zone label and code
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `label` the value `"Zone "` and the variable
`code` the value `"3C"`. Print the result of concatenating `label`
and `code` (using `+`).

```starter
# your code here
```

```expected
Zone 3C
```

```tests
assert label == "Zone "
assert code == "3C"
```

```solution
label = "Zone "
code = "3C"
print(label + code)
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
