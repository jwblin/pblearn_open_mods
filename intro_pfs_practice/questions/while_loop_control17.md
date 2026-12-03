---
id: intro_pfs_practice.while_loop_control17
type: code
title: Skipping a corrupted reading with continue (acoustician)
teaches: while_loop_control
requires: while_loops_basic
---
A acoustician sums 5 noise readings numbered `1` through `5`, but reading `4` is known to be corrupted and must be left out of the total. Assign `reading` the value `0` and `total` the value `0`. Using a `while` loop that increments `reading` by `1` while it is below `5`, use `continue` to skip adding `reading` to `total` whenever `reading` equals `4`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
11
```

```tests
assert reading == 5
assert total == 11
```

```solution
reading = 0
total = 0
while reading < 5:
    reading += 1
    if reading == 4:
        continue
    total += reading
print(total)
```
