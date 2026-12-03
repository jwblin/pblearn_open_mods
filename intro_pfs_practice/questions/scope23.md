---
id: intro_pfs_practice.scope23
type: code
title: Confirming an in-place list edit inside a function does persist (temperature)
teaches: scope
requires: functions_intermed
---
Unlike reassigning a parameter, mutating a *mutable* argument in place (like a list) does change the caller's own object, since both names point to the same list. Assign `temperature_log` the list `[3.4, 18.4, 14.1]`. Define a function named `correct_first` that takes one parameter, `log`, and adds `10` to `log[0]` in place (no `return` needed). Call `correct_first(temperature_log)`, then print `temperature_log`.

```starter
temperature_log = [3.4, 18.4, 14.1]
# your code here
```

```expected
[13.4, 18.4, 14.1]
```

```tests
assert temperature_log == [13.4, 18.4, 14.1]
```

```solution
temperature_log = [3.4, 18.4, 14.1]


def correct_first(log):
    log[0] = log[0] + 10


correct_first(temperature_log)
print(temperature_log)
```
