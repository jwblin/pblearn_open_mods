---
id: intro_pfs_practice.type_conversion5
type: code
title: Building a status message from a tank's pressure
teaches: type_conversion
requires: numeric_types, strings
---

A tank's pressure reads `212.5` kPa. Assign `pressure` the value
`212.5`. Convert it to a string and concatenate it before the text
`' kPa measured'` to build `status`, then print `status`.

```starter
# your code here
```

```expected
212.5 kPa measured
```

```tests
assert pressure == 212.5
assert status == "212.5 kPa measured"
```

```solution
pressure = 212.5
status = str(pressure) + " kPa measured"
print(status)
```
