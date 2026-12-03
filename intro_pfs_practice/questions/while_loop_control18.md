---
id: intro_pfs_practice.while_loop_control18
type: code
title: Skipping a corrupted reading with continue (seismologist)
teaches: while_loop_control
requires: while_loops_basic
---
A seismologist sums 7 tremor readings numbered `1` through `7`, but reading `5` is known to be corrupted and must be left out of the total. Assign `reading` the value `0` and `total` the value `0`. Using a `while` loop that increments `reading` by `1` while it is below `7`, use `continue` to skip adding `reading` to `total` whenever `reading` equals `5`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
23
```

```tests
assert reading == 7
assert total == 23
```

```solution
reading = 0
total = 0
while reading < 7:
    reading += 1
    if reading == 5:
        continue
    total += reading
print(total)
```
