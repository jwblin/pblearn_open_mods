---
id: intro_pfs_practice.type_conversion38
type: code
title: Building a status message from a dam reservoir level
teaches: type_conversion
requires: numeric_types, strings
---

A dam's reservoir reads `88.2` percent full. Assign `level` the
value `88.2`. Convert it to a string and concatenate it before the
text `'% full'` to build `status`, then print `status`.

```starter
# your code here
```

```expected
88.2% full
```

```tests
assert level == 88.2
assert status == "88.2% full"
```

```solution
level = 88.2
status = str(level) + "% full"
print(status)
```
