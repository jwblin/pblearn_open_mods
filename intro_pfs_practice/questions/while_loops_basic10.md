---
id: intro_pfs_practice.while_loops_basic10
type: code
title: Filling a ballast tank to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A ballast tank fills by `3.0` liters each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `3.0` to `volume` until it is at least `24.0`, then print `volume`.

```starter
# your code here
```

```expected
24.0
```

```tests
assert volume == 24.0
```

```solution
volume = 0.0
while volume < 24.0:
    volume += 3.0
print(volume)
```
