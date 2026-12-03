---
id: intro_pfs_practice.while_loops_basic26
type: code
title: Filling a flour silo to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A flour silo fills by `1.0` kg each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `1.0` to `volume` until it is at least `8.0`, then print `volume`.

```starter
# your code here
```

```expected
8.0
```

```tests
assert volume == 8.0
```

```solution
volume = 0.0
while volume < 8.0:
    volume += 1.0
print(volume)
```
