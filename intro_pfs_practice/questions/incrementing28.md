---
id: intro_pfs_practice.incrementing28
type: code
title: Updating a value with explicit division reassignment (signal_strength)
teaches: incrementing
requires: arithmetic
---
A signal is attenuated to one-eighth its original strength. Assign `signal_strength` the value `160`. Using the form `signal_strength = signal_strength / 8`, update `signal_strength`, then print it.

```starter
# your code here
```

```expected
20.0
```

```tests
assert signal_strength == 20.0
```

```solution
signal_strength = 160
signal_strength = signal_strength / 8
print(signal_strength)
```
