---
id: intro_pfs_practice.scope20
type: code
title: Confirming an in-place list edit inside a function does persist (voltage)
teaches: scope
requires: functions_intermed
---
Unlike reassigning a parameter, mutating a *mutable* argument in place (like a list) does change the caller's own object, since both names point to the same list. Assign `voltage_log` the list `[15.9, 1.6, 17.5]`. Define a function named `correct_first` that takes one parameter, `log`, and adds `2` to `log[0]` in place (no `return` needed). Call `correct_first(voltage_log)`, then print `voltage_log`.

```starter
voltage_log = [15.9, 1.6, 17.5]
# your code here
```

```expected
[17.9, 1.6, 17.5]
```

```tests
assert voltage_log == [17.9, 1.6, 17.5]
```

```solution
voltage_log = [15.9, 1.6, 17.5]


def correct_first(log):
    log[0] = log[0] + 2


correct_first(voltage_log)
print(voltage_log)
```
