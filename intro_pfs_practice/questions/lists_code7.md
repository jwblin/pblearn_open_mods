---
id: intro_pfs_practice.lists_code7
type: code
title: Correcting a miscalibrated reading in a list of vibration readings
teaches: lists
requires: variables
---
A vibration reading at index `1` in `[42.9, 43.5, 19.6, 23.2, 41.9]` was miscalibrated. Assign `vibration` that list, then replace the reading at index `1` with `19.1`. Print `vibration`.

```starter
# your code here
```

```expected
[42.9, 19.1, 19.6, 23.2, 41.9]
```

```tests
assert vibration == [42.9, 19.1, 19.6, 23.2, 41.9]
```

```solution
vibration = [42.9, 43.5, 19.6, 23.2, 41.9]
vibration[1] = 19.1
print(vibration)
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
