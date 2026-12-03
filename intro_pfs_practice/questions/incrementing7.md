---
id: intro_pfs_practice.incrementing7
type: code
title: Updating a value with the += operator (tank_volume)
teaches: incrementing
requires: arithmetic
---
A pump adds `9` liters to a holding tank during a short cycle. Assign `tank_volume` the value `220`. Using the `+=` operator, update `tank_volume`, then print it.

```starter
# your code here
```

```expected
229
```

```tests
assert tank_volume == 229
```

```solution
tank_volume = 220
tank_volume += 9
print(tank_volume)
```
