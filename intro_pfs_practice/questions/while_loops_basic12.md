---
id: intro_pfs_practice.while_loops_basic12
type: code
title: Filling a feed bin to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A feed bin fills by `3.0` kg each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `3.0` to `volume` until it is at least `18.0`, then print `volume`.

```starter
# your code here
```

```expected
18.0
```

```tests
assert volume == 18.0
```

```solution
volume = 0.0
while volume < 18.0:
    volume += 3.0
print(volume)
```
