---
id: intro_pfs_practice.lists_code11
type: code
title: Correcting two miscalibrated readings in a list of pH readings
teaches: lists
requires: variables
---
Two readings in `[43.9, 16.4, 33.1, 20.4, 45.8]` were miscalibrated: the reading at index `3` should be `14.0`, and the reading at index `1` should be `13.1`. Assign `ph` that list, make both corrections, then print `ph`.

```starter
# your code here
```

```expected
[43.9, 13.1, 33.1, 14.0, 45.8]
```

```tests
assert ph == [43.9, 13.1, 33.1, 14.0, 45.8]
```

```solution
ph = [43.9, 16.4, 33.1, 20.4, 45.8]
ph[3] = 14.0
ph[1] = 13.1
print(ph)
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
