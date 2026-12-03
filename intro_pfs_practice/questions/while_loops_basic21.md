---
id: intro_pfs_practice.while_loops_basic21
type: code
title: Filling a mixing vat to capacity with a while loop
teaches: while_loops_basic
requires: conditionals, incrementing
---
A mixing vat fills by `2.5` liters each pump cycle. Assign `volume` the value `0.0`. Using a loop, add `2.5` to `volume` until it is at least `12.5`, then print `volume`.

```starter
# your code here
```

```expected
12.5
```

```tests
assert volume == 12.5
```

```solution
volume = 0.0
while volume < 12.5:
    volume += 2.5
print(volume)
```

```learn_more
For more information on while loops, see Section 8.2.4 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
