---
id: intro_pfs_practice.while_loops_basic18
type: code
title: Filling a cistern to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A cistern fills by `1.0` liters each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `1.0` to `volume` until it is at least `3.0`, then print `volume`.

```starter
# your code here
```

```expected
3.0
```

```tests
assert volume == 3.0
```

```solution
volume = 0.0
while volume < 3.0:
    volume += 1.0
print(volume)
```
