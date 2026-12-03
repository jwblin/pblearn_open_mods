---
id: intro_pfs_practice.type_conversion33
type: code
title: Building a label from a cask number
teaches: type_conversion
requires: numeric_types, strings
---

A whisky cask's number is `48`. Assign `cask_number` the value
`48`. Convert it to a string and concatenate it after the text
`'Cask #'` to build `label`, then print `label`.

```starter
# your code here
```

```expected
Cask #48
```

```tests
assert cask_number == 48
assert label == "Cask #48"
```

```solution
cask_number = 48
label = "Cask #" + str(cask_number)
print(label)
```
