---
id: intro_pfs_practice.while_loops_basic29
type: code
title: Filling a grain elevator to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A grain elevator fills by `2.5` bushels each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `2.5` to `volume` until it is at least `17.5`, then print `volume`.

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

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
