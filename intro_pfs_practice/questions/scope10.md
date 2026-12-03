---
id: intro_pfs_practice.scope10
type: code
title: Confirming a same-named parameter doesn't alias the global (mass)
teaches: scope
requires: functions_intermed
---
A log keeps a global `mass` reading, and a correction function needs to adjust *a* mass by `3` without ever touching that original reading. Assign `mass` the value `30`. Define a function named `adjust` that takes one parameter, also named `mass`, and returns that parameter plus `3` -- confirm this never changes the global `mass`, since the parameter is its own separate local value regardless of sharing the same name. Call `adjust(mass)`, assigning the result to `adjusted`, and print `mass`, then print `adjusted`.

```starter
mass = 30
# your code here
```

```expected
30
33
```

```tests
assert mass == 30
assert adjusted == 33
```

```solution
mass = 30


def adjust(mass):
    mass = mass + 3
    return mass


adjusted = adjust(mass)
print(mass)
print(adjusted)
```
