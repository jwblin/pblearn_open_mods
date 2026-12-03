---
id: intro_pfs_practice.while_loops_basic2
type: code
title: Filling a reservoir to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A reservoir fills by `2.5` gallons each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `2.5` to `volume` until it is at least `15.0`, then print `volume`.

```starter
# your code here
```

```expected
15.0
```

```tests
assert volume == 15.0
```

```solution
volume = 0.0
while volume < 15.0:
    volume += 2.5
print(volume)
```
