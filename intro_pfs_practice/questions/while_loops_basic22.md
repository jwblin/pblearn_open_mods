---
id: intro_pfs_practice.while_loops_basic22
type: code
title: Filling a algae pond to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A algae pond fills by `2.5` m3 each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `2.5` to `volume` until it is at least `17.5`, then print `volume`.

```starter
# your code here
```

```expected
17.5
```

```tests
assert volume == 17.5
```

```solution
volume = 0.0
while volume < 17.5:
    volume += 2.5
print(volume)
```
