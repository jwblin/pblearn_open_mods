---
id: intro_pfs_practice.input_validation36
type: code
title: Rejecting a laser pulse duration that isn't physically possible
teaches: input_validation
requires: error_handling, conditionals
---
An optics lab should refuse a laser-pulse-duration value of zero or below, since no real pulse has a duration that isn't strictly positive. Define a function named `validate_pulse_duration` that takes one
parameter, `ns`: if `ns` is at or below 0, `raise` a
`ValueError` with the message `"pulse duration must be positive"`; otherwise return
`ns`. Using a `try`/`except` block, call `validate_pulse_duration(0)`;
if a `ValueError` is raised, print its message.

```starter
# your code here
```

```expected
pulse duration must be positive
```

```solution
def validate_pulse_duration(ns):
    if ns <= 0:
        raise ValueError("pulse duration must be positive")
    return ns


try:
    validate_pulse_duration(0)
except ValueError as e:
    print(e)
```
