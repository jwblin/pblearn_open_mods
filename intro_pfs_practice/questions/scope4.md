---
id: intro_pfs_practice.scope4
type: code
title: Confirming a same-named parameter doesn't alias the global (depth)
teaches: scope
requires: functions_intermed
---
A log keeps a global `depth` reading, and a correction function needs to adjust *a* depth by `8` without ever touching that original reading. Assign `depth` the value `45`. Define a function named `adjust` that takes one parameter, also named `depth`, and returns that parameter plus `8` -- confirm this never changes the global `depth`, since the parameter is its own separate local value regardless of sharing the same name. Call `adjust(depth)`, assigning the result to `adjusted`, and print `depth`, then print `adjusted`.

```starter
depth = 45
# your code here
```

```expected
45
53
```

```tests
assert depth == 45
assert adjusted == 53
```

```solution
depth = 45


def adjust(depth):
    depth = depth + 8
    return depth


adjusted = adjust(depth)
print(depth)
print(adjusted)
```
