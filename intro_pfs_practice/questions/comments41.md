---
id: intro_pfs_practice.comments41
type: code
title: Disabling a wrong-channel oscilloscope trace
teaches: comments
requires: output
---

Change the starter code by disabling the wrong-channel trace with a
comment symbol, keeping the correct trace.

```starter
print("Channel 1 (wrong probe): 0.0 V")
print("Channel 2 (correct probe): 3.3 V")
```

```expected
Channel 2 (correct probe): 3.3 V
```

```solution
# print("Channel 1 (wrong probe): 0.0 V")
print("Channel 2 (correct probe): 3.3 V")
```
