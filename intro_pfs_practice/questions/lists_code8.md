---
id: intro_pfs_practice.lists_code8
type: code
title: Correcting a miscalibrated reading in a list of soil moisture readings
teaches: lists
requires: variables
---
A soil moisture reading at index `1` in `[11.3, 14.1, 46.9, 32.8, 30.8]` was miscalibrated. Assign `moisture` that list, then replace the reading at index `1` with `27.2`. Print `moisture`.

```starter
# your code here
```

```expected
[11.3, 27.2, 46.9, 32.8, 30.8]
```

```tests
assert moisture == [11.3, 27.2, 46.9, 32.8, 30.8]
```

```solution
moisture = [11.3, 14.1, 46.9, 32.8, 30.8]
moisture[1] = 27.2
print(moisture)
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
