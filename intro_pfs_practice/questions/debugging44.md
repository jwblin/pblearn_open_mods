---
id: intro_pfs_practice.debugging44
type: code
title: Verifying a function against a hand-worked density calculation
teaches: debugging
requires: functions_intermed
---
A sample's density is $$\rho = \frac{\text{mass}}{\text{volume}}$$. Define a function named `density` that takes 2 parameters, `mass`, `volume`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `mass` of `50`, a `volume` of `5`, the result worked out by hand is `10.0`. Using an `assert` statement, confirm `density(50, 5)` equals `10.0` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def density(mass, volume):
    return mass / volume


assert density(50, 5) == 10.0
print("verified")
```
