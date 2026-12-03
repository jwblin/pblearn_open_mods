---
id: intro_pfs_practice.error_handling22
type: code
title: Raising a clear error when yield is above 100
teaches: error_handling
requires: functions_intermed
---
A reaction-yield tracker should refuse a percent yield that isn't physically possible. Define a function named `validate_yield` that takes one
parameter, `percent`: if `percent` is above 100, `raise` a
`ValueError` with the message `"percent yield cannot exceed 100"`; otherwise return
`percent`. Using a `try`/`except` block, call `validate_yield(120)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
percent yield cannot exceed 100
```

```solution
def validate_yield(percent):
    if percent > 100:
        raise ValueError("percent yield cannot exceed 100")
    return percent


try:
    validate_yield(120)
except ValueError as e:
    print(e)
```
