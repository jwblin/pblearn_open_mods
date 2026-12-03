---
id: intro_pfs_practice.debugging16
type: short
title: Naming the error type from importing a module that doesn't exist
teaches: debugging
requires: functions_intermed
answer:
  - ModuleNotFoundError
---
Without running any code, what type of error does the
following code raise?

```
import numpyy as np
print(np.pi)
```
