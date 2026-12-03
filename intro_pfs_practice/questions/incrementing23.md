---
id: intro_pfs_practice.incrementing23
type: code
title: Updating a value with the *= operator (particles)
teaches: incrementing
requires: arithmetic
---
A chain reaction doubles the number of active particles each step. Assign `particles` the value `25`. Using the `*=` operator, update `particles`, then print it.

```starter
# your code here
```

```expected
50
```

```tests
assert particles == 50
```

```solution
particles = 25
particles *= 2
print(particles)
```
