---
id: intro_pfs_practice.while_loops_basic8
type: code
title: Filling a hopper to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A hopper fills by `2.5` kg each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `2.5` to `volume` until it is at least `12.5`, then print `volume`.

```starter
# your code here
```

```expected
12.5
```

```tests
assert volume == 12.5
```

```solution
volume = 0.0
while volume < 12.5:
    volume += 2.5
print(volume)
```
