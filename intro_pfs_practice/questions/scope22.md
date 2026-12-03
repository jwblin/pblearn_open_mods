---
id: intro_pfs_practice.scope22
type: code
title: Confirming an in-place list edit inside a function does persist (mass)
teaches: scope
requires: functions_intermed
---
Unlike reassigning a parameter, mutating a *mutable* argument in place (like a list) does change the caller's own object, since both names point to the same list. Assign `mass_log` the list `[14.9, 3.4, 13.7]`. Define a function named `correct_first` that takes one parameter, `log`, and adds `3` to `log[0]` in place (no `return` needed). Call `correct_first(mass_log)`, then print `mass_log`.

```starter
mass_log = [14.9, 3.4, 13.7]
# your code here
```

```expected
[17.9, 3.4, 13.7]
```

```tests
assert mass_log == [17.9, 3.4, 13.7]
```

```solution
mass_log = [14.9, 3.4, 13.7]


def correct_first(log):
    log[0] = log[0] + 3


correct_first(mass_log)
print(mass_log)
```
