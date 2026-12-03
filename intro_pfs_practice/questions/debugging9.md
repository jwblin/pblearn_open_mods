---
id: intro_pfs_practice.debugging9
type: short
title: Naming the error type from looking up a missing settings key
teaches: debugging
requires: functions_intermed
answer:
  - KeyError
---
Without running any code, what type of error does the
following code raise?

```
settings = {"rate": 5}
print(settings["threshold"])
```
