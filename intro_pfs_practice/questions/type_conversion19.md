---
id: intro_pfs_practice.type_conversion19
type: code
title: Building a status message from a battery's charge
teaches: type_conversion
requires: numeric_types, strings
---

A battery's charge reads `72` percent. Assign `charge` the value
`72`. Convert it to a string and concatenate it before the text
`'% charged'` to build `status`, then print `status`.

```starter
# your code here
```

```expected
72% charged
```

```tests
assert charge == 72
assert status == "72% charged"
```

```solution
charge = 72
status = str(charge) + "% charged"
print(status)
```
