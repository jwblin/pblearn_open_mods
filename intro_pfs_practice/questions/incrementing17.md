---
id: intro_pfs_practice.incrementing17
type: code
title: Updating a value with the -= operator (altitude_km)
teaches: incrementing
requires: arithmetic
---
A satellite's orbital altitude decays by `2` km after a year of drag. Assign `altitude_km` the value `420`. Using the `-=` operator, update `altitude_km`, then print it.

```starter
# your code here
```

```expected
418
```

```tests
assert altitude_km == 418
```

```solution
altitude_km = 420
altitude_km -= 2
print(altitude_km)
```
