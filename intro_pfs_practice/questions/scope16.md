---
id: intro_pfs_practice.scope16
type: code
title: Confirming an in-place list edit inside a function does persist (depth)
teaches: scope
requires: functions_intermed
---
Unlike reassigning a parameter, mutating a *mutable* argument in place (like a list) does change the caller's own object, since both names point to the same list. Assign `depth_log` the list `[12.0, 15.8, 13.6]`. Define a function named `correct_first` that takes one parameter, `log`, and adds `8` to `log[0]` in place (no `return` needed). Call `correct_first(depth_log)`, then print `depth_log`.

```starter
depth_log = [12.0, 15.8, 13.6]
# your code here
```

```expected
[20.0, 15.8, 13.6]
```

```tests
assert depth_log == [20.0, 15.8, 13.6]
```

```solution
depth_log = [12.0, 15.8, 13.6]


def correct_first(log):
    log[0] = log[0] + 8


correct_first(depth_log)
print(depth_log)
```
