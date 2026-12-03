---
id: intro_pfs_practice.incrementing2
type: code
title: Updating a value with explicit reassignment (setpoint)
teaches: incrementing
requires: arithmetic
---
A thermostat's setpoint is raised by `2` degrees for the evening. Assign `setpoint` the value `68`. Using the form `setpoint = setpoint + 2`, update `setpoint`, then print it.

```starter
# your code here
```

```expected
70
```

```tests
assert setpoint == 70
```

```solution
setpoint = 68
setpoint = setpoint + 2
print(setpoint)
```
