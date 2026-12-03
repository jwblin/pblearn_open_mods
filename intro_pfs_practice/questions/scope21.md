---
id: intro_pfs_practice.scope21
type: code
title: Confirming an in-place list edit inside a function does persist (depth)
teaches: scope
requires: functions_intermed
---
Unlike reassigning a parameter, mutating a *mutable* argument in place (like a list) does change the caller's own object, since both names point to the same list. Assign `depth_log` the list `[17.0, 5.1, 14.8]`. Define a function named `correct_first` that takes one parameter, `log`, and adds `8` to `log[0]` in place (no `return` needed). Call `correct_first(depth_log)`, then print `depth_log`.

```starter
depth_log = [17.0, 5.1, 14.8]
# your code here
```

```expected
[25.0, 5.1, 14.8]
```

```tests
assert depth_log == [25.0, 5.1, 14.8]
```

```solution
depth_log = [17.0, 5.1, 14.8]


def correct_first(log):
    log[0] = log[0] + 8


correct_first(depth_log)
print(depth_log)
```
