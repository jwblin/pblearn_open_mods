---
id: intro_pfs_practice.incrementing32
type: code
title: Updating a value with the /= operator (pressure)
teaches: incrementing
requires: arithmetic
---
A hydraulic pressure reading is scaled down to one-quarter for a bench test. Assign `pressure` the value `480`. Using the `/=` operator, update `pressure`, then print it.

```starter
# your code here
```

```expected
120.0
```

```tests
assert pressure == 120.0
```

```solution
pressure = 480
pressure /= 4
print(pressure)
```
