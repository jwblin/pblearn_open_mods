---
id: intro_pfs_practice.debugging43
type: code
title: Verifying a function against a hand-worked Ohm's law voltage
teaches: debugging
requires: functions_intermed
---
Ohm's law gives a circuit's voltage as $$V = I \times R$$. Define a function named `ohms_law_voltage` that takes 2 parameters, `current`, `resistance`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `current` of `3`, a `resistance` of `4`, the result worked out by hand is `12`. Using an `assert` statement, confirm `ohms_law_voltage(3, 4)` equals `12` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def ohms_law_voltage(current, resistance):
    return current * resistance


assert ohms_law_voltage(3, 4) == 12
print("verified")
```
