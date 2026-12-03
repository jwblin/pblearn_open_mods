---
id: intro_pfs_practice.while_loops_basic19
type: code
title: Filling a accumulator to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A accumulator fills by `1.5` psi each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `1.5` to `volume` until it is at least `6.0`, then print `volume`.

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

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
