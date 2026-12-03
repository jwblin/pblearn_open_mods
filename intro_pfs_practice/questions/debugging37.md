---
id: intro_pfs_practice.debugging37
type: mc
title: Predicting the error type from accessing a missing configuration key
teaches: debugging
requires: functions_intermed
choices:
  - IndexError
  - AttributeError
  - KeyError
  - TypeError
answer: c
---
Without running any code, what type of error does the following code raise?

```
config = {"gain": 2.0}
print(config["offset"])
```
