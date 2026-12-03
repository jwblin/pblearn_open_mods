---
id: intro_pfs_practice.conditionals38
type: code
title: Logging a voltage trip check with no matching branch
teaches: conditionals
requires: booleans
---
A voltage reading of `5` is checked against a trip threshold of
`10`. Assign `voltage` the value `5`. Print `trip` only if
`voltage` is greater than `10`, then print `done` unconditionally,
regardless of whether the trip check fired.

```starter
# your code here
```

```expected
done
```

```tests
assert voltage == 5
```

```solution
voltage = 5
if voltage > 10:
    print("trip")
print("done")
```
