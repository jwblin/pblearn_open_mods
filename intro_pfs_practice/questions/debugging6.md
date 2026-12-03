---
id: intro_pfs_practice.debugging6
type: short
title: Naming the error type from an out-of-range tuple position
teaches: debugging
requires: functions_intermed
answer:
  - IndexError
---
Without running any code, what type of error does the
following code raise?

```
coordinates = (1, 2, 3)
print(coordinates[10])
```
