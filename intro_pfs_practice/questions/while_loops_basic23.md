---
id: intro_pfs_practice.while_loops_basic23
type: code
title: Filling a dam reservoir to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A dam reservoir fills by `1.5` m3 each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `1.5` to `volume` until it is at least `10.5`, then print `volume`.

```starter
# your code here
```

```expected
10.5
```

```tests
assert volume == 10.5
```

```solution
volume = 0.0
while volume < 10.5:
    volume += 1.5
print(volume)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
