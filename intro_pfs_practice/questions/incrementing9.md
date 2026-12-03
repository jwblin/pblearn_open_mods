---
id: intro_pfs_practice.incrementing9
type: code
title: Updating a value with the += operator (co2_ppm)
teaches: incrementing
requires: arithmetic
---
A greenhouse's CO2 level rises by `25` ppm after a morning venting delay. Assign `co2_ppm` the value `410`. Using the `+=` operator, update `co2_ppm`, then print it.

```starter
# your code here
```

```expected
435
```

```tests
assert co2_ppm == 435
```

```solution
co2_ppm = 410
co2_ppm += 25
print(co2_ppm)
```
