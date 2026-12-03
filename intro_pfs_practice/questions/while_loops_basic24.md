---
id: intro_pfs_practice.while_loops_basic24
type: code
title: Filling a sump to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A sump fills by `1.5` liters each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `1.5` to `volume` until it is at least `12.0`, then print `volume`.

```starter
# your code here
```

```expected
12.0
```

```tests
assert volume == 12.0
```

```solution
volume = 0.0
while volume < 12.0:
    volume += 1.5
print(volume)
```
