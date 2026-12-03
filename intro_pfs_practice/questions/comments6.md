---
id: intro_pfs_practice.comments6
type: code
title: Silencing a robot arm diagnostic
teaches: comments
requires: output
---

Change the starter code by disabling the diagnostic line with a
comment symbol.

```starter
print("Joint angle: 47.2 deg")
print("DIAGNOSTIC: encoder noise spike")
```

```expected
Joint angle: 47.2 deg
```

```solution
print("Joint angle: 47.2 deg")
# print("DIAGNOSTIC: encoder noise spike")
```
