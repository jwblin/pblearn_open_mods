---
id: intro_pfs_practice.incrementing5
type: code
title: Updating a value with explicit reassignment (cycle_count)
teaches: incrementing
requires: arithmetic
---
A battery pack gains `8` charge cycles after a maintenance log update. Assign `cycle_count` the value `120`. Using the form `cycle_count = cycle_count + 8`, update `cycle_count`, then print it.

```starter
# your code here
```

```expected
128
```

```tests
assert cycle_count == 128
```

```solution
cycle_count = 120
cycle_count = cycle_count + 8
print(cycle_count)
```
