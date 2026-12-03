---
id: intro_pfs_practice.strings31
type: code
title: Combining a quarry block label and code
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `label` the value `"Block "` and the variable
`code` the value `"5Q"`. Print the result of concatenating `label`
and `code` (using `+`).

```starter
# your code here
```

```expected
Block 5Q
```

```tests
assert label == "Block "
assert code == "5Q"
```

```solution
label = "Block "
code = "5Q"
print(label + code)
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
