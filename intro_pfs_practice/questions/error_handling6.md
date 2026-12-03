---
id: intro_pfs_practice.error_handling6
type: code
title: Raising a clear error when rpm is negative
teaches: error_handling
requires: functions_intermed
---
A flywheel monitor should refuse a rotational speed reading that isn't physically possible. Define a function named `validate_rpm` that takes one
parameter, `rpm`: if `rpm` is negative, `raise` a
`ValueError` with the message `"rpm cannot be negative"`; otherwise return
`rpm`. Using a `try`/`except` block, call `validate_rpm(-500)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
rpm cannot be negative
```

```solution
def validate_rpm(rpm):
    if rpm < 0:
        raise ValueError("rpm cannot be negative")
    return rpm


try:
    validate_rpm(-500)
except ValueError as e:
    print(e)
```
