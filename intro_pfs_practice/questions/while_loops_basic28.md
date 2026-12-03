---
id: intro_pfs_practice.while_loops_basic28
type: code
title: Filling a ice bunker to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A ice bunker fills by `5.0` kg each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `5.0` to `volume` until it is at least `25.0`, then print `volume`.

```starter
# your code here
```

```expected
25.0
```

```tests
assert volume == 25.0
```

```solution
volume = 0.0
while volume < 25.0:
    volume += 5.0
print(volume)
```
