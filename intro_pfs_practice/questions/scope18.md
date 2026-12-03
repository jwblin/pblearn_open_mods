---
id: intro_pfs_practice.scope18
type: code
title: Confirming an in-place list edit inside a function does persist (temperature)
teaches: scope
requires: functions_intermed
---
Unlike reassigning a parameter, mutating a *mutable* argument in place (like a list) does change the caller's own object, since both names point to the same list. Assign `temperature_log` the list `[3.8, 14.7, 4.2]`. Define a function named `correct_first` that takes one parameter, `log`, and adds `10` to `log[0]` in place (no `return` needed). Call `correct_first(temperature_log)`, then print `temperature_log`.

```starter
temperature_log = [3.8, 14.7, 4.2]
# your code here
```

```expected
[13.8, 14.7, 4.2]
```

```tests
assert temperature_log == [13.8, 14.7, 4.2]
```

```solution
temperature_log = [3.8, 14.7, 4.2]


def correct_first(log):
    log[0] = log[0] + 10


correct_first(temperature_log)
print(temperature_log)
```
