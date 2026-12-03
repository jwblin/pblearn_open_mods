---
id: intro_pfs_practice.while_loop_control27
type: code
title: Skipping a corrupted reading with continue (glaciologist)
teaches: while_loop_control
requires: while_loops_basic
---
A glaciologist sums 5 ice-core readings numbered `1` through `5`, but reading `2` is known to be corrupted and must be left out of the total. Assign `reading` the value `0` and `total` the value `0`. Using a `while` loop that increments `reading` by `1` while it is below `5`, use `continue` to skip adding `reading` to `total` whenever `reading` equals `2`; otherwise add it. Print `total`.

```starter
# your code here
```

```expected
13
```

```tests
assert reading == 5
assert total == 13
```

```solution
reading = 0
total = 0
while reading < 5:
    reading += 1
    if reading == 2:
        continue
    total += reading
print(total)
```
