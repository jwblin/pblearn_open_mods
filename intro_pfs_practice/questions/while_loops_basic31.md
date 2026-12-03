---
id: intro_pfs_practice.while_loops_basic31
type: code
title: Filling a vacuum chamber to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A vacuum chamber fills by `2.0` torr each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `2.0` to `volume` until it is at least `10.0`, then print `volume`.

```starter
# your code here
```

```expected
10.0
```

```tests
assert volume == 10.0
```

```solution
volume = 0.0
while volume < 10.0:
    volume += 2.0
print(volume)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
