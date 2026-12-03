---
id: intro_pfs_practice.incrementing11
type: code
title: Updating a value with explicit subtraction reassignment (thickness)
teaches: incrementing
requires: arithmetic
---
A rock face erodes, losing `3` cm of thickness per decade. Assign `thickness` the value `40`. Using the form `thickness = thickness - 3`, update `thickness`, then print it.

```starter
# your code here
```

```expected
37
```

```tests
assert thickness == 37
```

```solution
thickness = 40
thickness = thickness - 3
print(thickness)
```
