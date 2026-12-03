---
id: intro_pfs_practice.while_loops_basic4
type: code
title: Filling a fuel cell to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A fuel cell fills by `1.5` percent each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `1.5` to `volume` until it is at least `6.0`, then print `volume`.

```starter
# your code here
```

```expected
6.0
```

```tests
assert volume == 6.0
```

```solution
volume = 0.0
while volume < 6.0:
    volume += 1.5
print(volume)
```
