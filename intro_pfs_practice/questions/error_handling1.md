---
id: intro_pfs_practice.error_handling1
type: code
title: Raising a clear error when modulus is negative
teaches: error_handling
requires: functions_intermed
---
A materials-testing rig should refuse to record a sample's Young's modulus if the value given isn't physically possible. Define a function named `validate_modulus` that takes one
parameter, `modulus`: if `modulus` is negative, `raise` a
`ValueError` with the message `"modulus cannot be negative"`; otherwise return
`modulus`. Using a `try`/`except` block, call `validate_modulus(-10)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
modulus cannot be negative
```

```solution
def validate_modulus(modulus):
    if modulus < 0:
        raise ValueError("modulus cannot be negative")
    return modulus


try:
    validate_modulus(-10)
except ValueError as e:
    print(e)
```
