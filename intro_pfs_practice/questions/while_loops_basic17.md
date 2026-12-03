---
id: intro_pfs_practice.while_loops_basic17
type: code
title: Filling a holding pond to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A holding pond fills by `3.0` m3 each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `3.0` to `volume` until it is at least `9.0`, then print `volume`.

```starter
# your code here
```

```expected
9.0
```

```tests
assert volume == 9.0
```

```solution
volume = 0.0
while volume < 9.0:
    volume += 3.0
print(volume)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
