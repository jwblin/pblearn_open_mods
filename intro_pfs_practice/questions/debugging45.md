---
id: intro_pfs_practice.debugging45
type: code
title: Verifying a function against a hand-worked gravitational force
teaches: debugging
requires: functions_intermed
---
An object's weight on an idealized planet is $$F = \text{mass} \times g$$. Define a function named `gravity_force` that takes 2 parameters, `mass`, `g`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `mass` of `10`, a `g` of `10`, the result worked out by hand is `100`. Using an `assert` statement, confirm `gravity_force(10, 10)` equals `100` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def gravity_force(mass, g):
    return mass * g


assert gravity_force(10, 10) == 100
print("verified")
```
