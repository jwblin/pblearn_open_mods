---
id: intro_pfs_practice.type_conversion43
type: code
title: Building a label from a pallet number
teaches: type_conversion
requires: numeric_types, strings
---

A shipping pallet's number is `33`. Assign `pallet_number` the
value `33`. Convert it to a string and concatenate it after the
text `'Pallet #'` to build `label`, then print `label`.

```starter
# your code here
```

```expected
Pallet #33
```

```tests
assert pallet_number == 33
assert label == "Pallet #33"
```

```solution
pallet_number = 33
label = "Pallet #" + str(pallet_number)
print(label)
```
