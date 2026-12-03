---
id: intro_pfs_practice.input_validation29
type: code
title: Rejecting a wind-turbine rotor speed outside its rated range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A wind-turbine controller should refuse a rotor-speed reading that falls outside the turbine's own rated range. Define a function named `validate_rotor_speed` that takes one
parameter, `rpm`: if `rpm` is below `0` or above
`20`, `raise` a `ValueError` with the message `"rotor speed out of rated range"`;
otherwise return `rpm`. Using a `try`/`except` block,
call `validate_rotor_speed(30)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
rotor speed out of rated range
```

```solution
def validate_rotor_speed(rpm):
    if rpm < 0 or rpm > 20:
        raise ValueError("rotor speed out of rated range")
    return rpm


try:
    validate_rotor_speed(30)
except ValueError as e:
    print(e)
```
