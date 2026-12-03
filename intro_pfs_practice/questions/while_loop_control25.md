---
id: intro_pfs_practice.while_loop_control25
type: code
title: Skipping a corrupted reading with continue (astronomer)
teaches: while_loop_control
requires: while_loops_basic
---
A astronomer sums 6 exposure readings numbered `1` through `6`, but reading `3` is known to be corrupted and must be left out of the total. Assign `reading` the value `0` and `total` the value `0`. Using a `while` loop that increments `reading` by `1` while it is below `6`, use `continue` to skip adding `reading` to `total` whenever `reading` equals `3`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
18
```

```tests
assert reading == 6
assert total == 18
```

```solution
reading = 0
total = 0
while reading < 6:
    reading += 1
    if reading == 3:
        continue
    total += reading
print(total)
```
