---
id: intro_pfs_practice.type_conversion3
type: code
title: Building a label from a well number
teaches: type_conversion
requires: numeric_types, strings
---

A well's id number is `14`. Assign `well_number` the value `14`.
Convert it to a string and concatenate it after the text
`'Well #'` to build `label`, then print `label`.

```starter
# your code here
```

```expected
Well #14
```

```tests
assert well_number == 14
assert label == "Well #14"
```

```solution
well_number = 14
label = "Well #" + str(well_number)
print(label)
```
