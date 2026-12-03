---
id: intro_pfs_practice.lists_code13
type: code
title: Correcting two miscalibrated readings in a list of voltage readings
teaches: lists
requires: variables
---
Two readings in `[3.3, 6.4, 31.7, 39.8, 21.7]` were miscalibrated: the reading at index `0` should be `19.7`, and the reading at index `3` should be `49.8`. Assign `voltages` that list, make both corrections, then print `voltages`.

```starter
# your code here
```

```expected
[19.7, 6.4, 31.7, 49.8, 21.7]
```

```tests
assert voltages == [19.7, 6.4, 31.7, 49.8, 21.7]
```

```solution
voltages = [3.3, 6.4, 31.7, 39.8, 21.7]
voltages[0] = 19.7
voltages[3] = 49.8
print(voltages)
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
