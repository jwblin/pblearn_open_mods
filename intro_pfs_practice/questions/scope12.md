---
id: intro_pfs_practice.scope12
type: code
title: Confirming a same-named parameter doesn't alias the global (pressure)
teaches: scope
requires: functions_intermed
---
A log keeps a global `pressure` reading, and a correction function needs to adjust *a* pressure by `5` without ever touching that original reading. Assign `pressure` the value `101`. Define a function named `adjust` that takes one parameter, also named `pressure`, and returns that parameter plus `5` -- confirm this never changes the global `pressure`, since the parameter is its own separate local value regardless of sharing the same name. Call `adjust(pressure)`, assigning the result to `adjusted`, and print `pressure`, then print `adjusted`.

```starter
pressure = 101
# your code here
```

```expected
101
106
```

```tests
assert pressure == 101
assert adjusted == 106
```

```solution
pressure = 101


def adjust(pressure):
    pressure = pressure + 5
    return pressure


adjusted = adjust(pressure)
print(pressure)
print(adjusted)
```
