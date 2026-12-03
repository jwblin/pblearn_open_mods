---
id: intro_pfs_practice.strings1
type: code
title: Combining a reactor label and code
teaches: strings
requires: quoting, variables, arithmetic
---

Assign the variable `label` the value `"Reactor "` and the variable
`code` the value `"7B"`. Print the result of concatenating `label`
and `code` (using `+`).

```starter
# your code here
```

```expected
Reactor 7B
```

```tests
assert label == "Reactor "
assert code == "7B"
```

```solution
label = "Reactor "
code = "7B"
print(label + code)
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
