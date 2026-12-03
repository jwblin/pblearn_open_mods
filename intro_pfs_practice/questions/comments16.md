---
id: intro_pfs_practice.comments16
type: code
title: Disabling a misfired engine test
teaches: comments
requires: output
---

Change the starter code by disabling the misfired test with a
comment symbol, keeping the successful one.

```starter
print("Test 1 (misfired): thrust 0 N")
print("Test 2 (nominal): thrust 850 N")
```

```expected
Test 2 (nominal): thrust 850 N
```

```solution
# print("Test 1 (misfired): thrust 0 N")
print("Test 2 (nominal): thrust 850 N")
```
