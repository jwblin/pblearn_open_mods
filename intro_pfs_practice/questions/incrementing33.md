---
id: intro_pfs_practice.incrementing33
type: code
title: Updating a value with the /= operator (exposure_time)
teaches: incrementing
requires: arithmetic
---
A telescope's exposure time is cut to one-tenth for a bright-target test. Assign `exposure_time` the value `600`. Using the `/=` operator, update `exposure_time`, then print it.

```starter
# your code here
```

```expected
60.0
```

```tests
assert exposure_time == 60.0
```

```solution
exposure_time = 600
exposure_time /= 10
print(exposure_time)
```
