---
id: intro_pfs_practice.debugging48
type: code
title: Verifying a function against a hand-worked wave speed
teaches: debugging
requires: functions_intermed
---
A wave's speed is $$v = f \times \lambda$$. Define a function named `wave_speed` that takes 2 parameters, `frequency`, `wavelength`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `frequency` of `5`, a `wavelength` of `3`, the result worked out by hand is `15`. Using an `assert` statement, confirm `wave_speed(5, 3)` equals `15` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def wave_speed(frequency, wavelength):
    return frequency * wavelength


assert wave_speed(5, 3) == 15
print("verified")
```
