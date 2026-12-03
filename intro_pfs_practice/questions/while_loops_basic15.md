---
id: intro_pfs_practice.while_loops_basic15
type: code
title: Filling a drum to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A drum fills by `5.0` liters each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `5.0` to `volume` until it is at least `20.0`, then print `volume`.

```starter
# your code here
```

```expected
20.0
```

```tests
assert volume == 20.0
```

```solution
volume = 0.0
while volume < 20.0:
    volume += 5.0
print(volume)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
