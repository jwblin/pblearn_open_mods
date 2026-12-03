---
id: intro_pfs_practice.scope8
type: code
title: Confirming a same-named parameter doesn't alias the global (voltage)
teaches: scope
requires: functions_intermed
---
A log keeps a global `voltage` reading, and a correction function needs to adjust *a* voltage by `2` without ever touching that original reading. Assign `voltage` the value `12`. Define a function named `adjust` that takes one parameter, also named `voltage`, and returns that parameter plus `2` -- confirm this never changes the global `voltage`, since the parameter is its own separate local value regardless of sharing the same name. Call `adjust(voltage)`, assigning the result to `adjusted`, and print `voltage`, then print `adjusted`.

```starter
voltage = 12
# your code here
```

```expected
12
14
```

```tests
assert voltage == 12
assert adjusted == 14
```

```solution
voltage = 12


def adjust(voltage):
    voltage = voltage + 2
    return voltage


adjusted = adjust(voltage)
print(voltage)
print(adjusted)
```
