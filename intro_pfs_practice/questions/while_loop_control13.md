---
id: intro_pfs_practice.while_loop_control13
type: code
title: Skipping a corrupted reading with continue (hydrologist)
teaches: while_loop_control
requires: while_loops_basic
---
A hydrologist sums 7 flow readings numbered `1` through `7`, but reading `2` is known to be corrupted and must be left out of the total. Assign `reading` the value `0` and `total` the value `0`. Using a `while` loop that increments `reading` by `1` while it is below `7`, use `continue` to skip adding `reading` to `total` whenever `reading` equals `2`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
26
```

```tests
assert reading == 7
assert total == 26
```

```solution
reading = 0
total = 0
while reading < 7:
    reading += 1
    if reading == 2:
        continue
    total += reading
print(total)
```
