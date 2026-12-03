---
id: intro_pfs_practice.scope11
type: code
title: Confirming a same-named parameter doesn't alias the global (temperature)
teaches: scope
requires: functions_intermed
---
A log keeps a global `temperature` reading, and a correction function needs to adjust *a* temperature by `10` without ever touching that original reading. Assign `temperature` the value `68`. Define a function named `adjust` that takes one parameter, also named `temperature`, and returns that parameter plus `10` -- confirm this never changes the global `temperature`, since the parameter is its own separate local value regardless of sharing the same name. Call `adjust(temperature)`, assigning the result to `adjusted`, and print `temperature`, then print `adjusted`.

```starter
temperature = 68
# your code here
```

```expected
68
78
```

```tests
assert temperature == 68
assert adjusted == 78
```

```solution
temperature = 68


def adjust(temperature):
    temperature = temperature + 10
    return temperature


adjusted = adjust(temperature)
print(temperature)
print(adjusted)
```
