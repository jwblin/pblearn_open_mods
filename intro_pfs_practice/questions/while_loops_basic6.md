---
id: intro_pfs_practice.while_loops_basic6
type: code
title: Filling a aquifer to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A aquifer fills by `5.0` meters each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `5.0` to `volume` until it is at least `35.0`, then print `volume`.

```starter
# your code here
```

```expected
35.0
```

```tests
assert volume == 35.0
```

```solution
volume = 0.0
while volume < 35.0:
    volume += 5.0
print(volume)
```
