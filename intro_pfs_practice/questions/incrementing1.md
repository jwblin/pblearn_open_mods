---
id: intro_pfs_practice.incrementing1
type: code
title: Updating a value with explicit reassignment (pressure)
teaches: incrementing
requires: arithmetic
---
A barometer's reading drifts upward by `4` hPa after recalibration. Assign `pressure` the value `1008`. Using the form `pressure = pressure + 4`, update `pressure`, then print it.

```starter
# your code here
```

```expected
1012
```

```tests
assert pressure == 1012
```

```solution
pressure = 1008
pressure = pressure + 4
print(pressure)
```
