---
id: intro_pfs_practice.arithmetic1-17
type: code
title: Counting seedlings across greenhouse trays
teaches: arithmetic
requires: numeric_types
---

A greenhouse has `9` trays of `15` seedlings each. Assign `trays`
the value `9` and `per_tray` the value `15`. Using the
multiplication operator, assign `total_seedlings` the total count,
then print `total_seedlings`.

```starter
# your code here
```

```expected
135
```

```tests
assert trays == 9
assert per_tray == 15
assert total_seedlings == 135
```

```solution
trays = 9
per_tray = 15
total_seedlings = trays * per_tray
print(total_seedlings)
```

```learn_more
For more information on arithmetic, see Section 2.2.1 in Lin et
al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
