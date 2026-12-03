---
id: intro_pfs_practice.error_handling3
type: code
title: Raising a clear error when concentration is negative
teaches: error_handling
requires: functions_intermed
---
A titration program should refuse a molar concentration that isn't physically possible. Define a function named `validate_concentration` that takes one
parameter, `molarity`: if `molarity` is negative, `raise` a
`ValueError` with the message `"concentration cannot be negative"`; otherwise return
`molarity`. Using a `try`/`except` block, call `validate_concentration(-2)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
concentration cannot be negative
```

```solution
def validate_concentration(molarity):
    if molarity < 0:
        raise ValueError("concentration cannot be negative")
    return molarity


try:
    validate_concentration(-2)
except ValueError as e:
    print(e)
```
