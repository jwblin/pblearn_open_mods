---
id: intro_pfs_practice.type_conversion24
type: code
title: Building a label from a specimen number
teaches: type_conversion
requires: numeric_types, strings
---

A specimen's number is `22`. Assign `specimen_number` the value
`22`. Convert it to a string and concatenate it after the text
`'Specimen #'` to build `label`, then print `label`.

```starter
# your code here
```

```expected
Specimen #22
```

```tests
assert specimen_number == 22
assert label == "Specimen #22"
```

```solution
specimen_number = 22
label = "Specimen #" + str(specimen_number)
print(label)
```
