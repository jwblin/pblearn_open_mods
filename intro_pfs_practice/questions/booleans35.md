---
id: intro_pfs_practice.booleans35
type: code
title: Checking a cold storage unit's temperature against a spoilage line
teaches: booleans
requires: variables
---
A cold storage unit's reading is `4.0`, checked against a value of `4.0`. Assign `storage_temp` the value `4.0` and `spoilage_line` the value `4.0`. Using a comparison operator, assign `safe_temp` the boolean result of whether `storage_temp` is at most `spoilage_line`, then print `safe_temp`.

```starter
# your code here
```

```expected
True
```

```tests
assert storage_temp == 4.0
assert spoilage_line == 4.0
assert safe_temp is True
```

```solution
storage_temp = 4.0
spoilage_line = 4.0
safe_temp = storage_temp <= spoilage_line
print(safe_temp)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
