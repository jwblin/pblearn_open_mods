---
id: intro_pfs_practice.debugging49
type: code
title: Verifying a function against a hand-worked resistor power
teaches: debugging
requires: functions_intermed
---
A resistor's dissipated power is $$P = I^2 \times R$$. Define a function named `resistor_power` that takes 2 parameters, `current`, `resistance`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `current` of `2`, a `resistance` of `5`, the result worked out by hand is `20`. Using an `assert` statement, confirm `resistor_power(2, 5)` equals `20` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def resistor_power(current, resistance):
    return current ** 2 * resistance


assert resistor_power(2, 5) == 20
print("verified")
```
