---
id: intro_pfs_practice.debugging50
type: code
title: Verifying a function against a hand-worked box volume
teaches: debugging
requires: functions_intermed
---
A rectangular box's volume is $$V = \text{length} \times \text{width} \times \text{height}$$. Define a function named `box_volume` that takes 3 parameters, `length`, `width`, `height`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `length` of `4`, a `width` of `3`, a `height` of `2`, the result worked out by hand is `24`. Using an `assert` statement, confirm `box_volume(4, 3, 2)` equals `24` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def box_volume(length, width, height):
    return length * width * height


assert box_volume(4, 3, 2) == 24
print("verified")
```
