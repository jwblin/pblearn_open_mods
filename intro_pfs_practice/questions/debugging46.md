---
id: intro_pfs_practice.debugging46
type: code
title: Verifying a function against a hand-worked electrical power
teaches: debugging
requires: functions_intermed
---
A circuit's power is $$P = V \times I$$. Define a function named `electrical_power` that takes 2 parameters, `voltage`, `current`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `voltage` of `12`, a `current` of `2`, the result worked out by hand is `24`. Using an `assert` statement, confirm `electrical_power(12, 2)` equals `24` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def electrical_power(voltage, current):
    return voltage * current


assert electrical_power(12, 2) == 24
print("verified")
```
