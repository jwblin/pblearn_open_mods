---
id: intro_pfs_practice.type_conversion40
type: code
title: Building a label from a greenhouse zone number
teaches: type_conversion
requires: numeric_types, strings
---

A greenhouse zone's number is `6`. Assign `zone_number` the value
`6`. Convert it to a string and concatenate it after the text
`'Zone #'` to build `label`, then print `label`.

```starter
# your code here
```

```expected
Zone #6
```

```tests
assert zone_number == 6
assert label == "Zone #6"
```

```solution
zone_number = 6
label = "Zone #" + str(zone_number)
print(label)
```
