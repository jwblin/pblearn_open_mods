---
id: intro_pfs_practice.input_validation40
type: code
title: Rejecting a motor speed that exceeds its rated maximum
teaches: input_validation
requires: error_handling, conditionals
---
A motor controller should refuse a commanded speed that exceeds the motor's own rated maximum, rather than letting it run past that limit. Define a function named `validate_motor_speed` that takes one
parameter, `rpm`: if `rpm` is above 8000, `raise` a
`ValueError` with the message `"speed exceeds rated maximum"`; otherwise return
`rpm`. Using a `try`/`except` block, call `validate_motor_speed(9000)`;
if a `ValueError` is raised, print its message.

```starter
# your code here
```

```expected
speed exceeds rated maximum
```

```solution
def validate_motor_speed(rpm):
    if rpm > 8000:
        raise ValueError("speed exceeds rated maximum")
    return rpm


try:
    validate_motor_speed(9000)
except ValueError as e:
    print(e)
```
