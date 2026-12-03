---
id: intro_pfs_practice.scope14
type: code
title: Confirming an in-place list edit inside a function does persist (pressure)
teaches: scope
requires: functions_intermed
---
Unlike reassigning a parameter, mutating a *mutable* argument in place (like a list) does change the caller's own object, since both names point to the same list. Assign `pressure_log` the list `[18.4, 12.0, 14.1]`. Define a function named `correct_first` that takes one parameter, `log`, and adds `5` to `log[0]` in place (no `return` needed). Call `correct_first(pressure_log)`, then print `pressure_log`.

```starter
pressure_log = [18.4, 12.0, 14.1]
# your code here
```

```expected
[23.4, 12.0, 14.1]
```

```tests
assert pressure_log == [23.4, 12.0, 14.1]
```

```solution
pressure_log = [18.4, 12.0, 14.1]


def correct_first(log):
    log[0] = log[0] + 5


correct_first(pressure_log)
print(pressure_log)
```
