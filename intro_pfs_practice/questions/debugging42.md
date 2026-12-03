---
id: intro_pfs_practice.debugging42
type: code
title: Verifying a function against a hand-worked kinetic energy
teaches: debugging
requires: functions_intermed
---
An object's kinetic energy is $$KE = \frac{1}{2} \times \text{mass} \times \text{velocity}^2$$. Define a function named `kinetic_energy` that takes 2 parameters, `mass`, `velocity`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `mass` of `2`, a `velocity` of `4`, the result worked out by hand is `16.0`. Using an `assert` statement, confirm `kinetic_energy(2, 4)` equals `16.0` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def kinetic_energy(mass, velocity):
    return 0.5 * mass * velocity ** 2


assert kinetic_energy(2, 4) == 16.0
print("verified")
```
