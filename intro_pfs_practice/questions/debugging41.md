---
id: intro_pfs_practice.debugging41
type: code
title: Verifying a function against a hand-worked rectangle perimeter
teaches: debugging
requires: functions_intermed
---
A rectangle's perimeter is $$P = 2 \times (\text{width} + \text{height})$$. Define a function named `rectangle_perimeter` that takes 2 parameters, `width`, `height`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `width` of `5`, a `height` of `3`, the result worked out by hand is `16`. Using an `assert` statement, confirm `rectangle_perimeter(5, 3)` equals `16` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def rectangle_perimeter(width, height):
    return 2 * (width + height)


assert rectangle_perimeter(5, 3) == 16
print("verified")
```
