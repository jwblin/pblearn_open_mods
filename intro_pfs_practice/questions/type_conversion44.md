---
id: intro_pfs_practice.type_conversion44
type: code
title: Building a status message from a vineyard brix reading
teaches: type_conversion
requires: numeric_types, strings
---

A vineyard's brix reading is `23.1`. Assign `brix` the value
`23.1`. Convert it to a string and concatenate it before the text
`' brix'` to build `status`, then print `status`.

```starter
# your code here
```

```expected
23.1 brix
```

```tests
assert brix == 23.1
assert status == "23.1 brix"
```

```solution
brix = 23.1
status = str(brix) + " brix"
print(status)
```
