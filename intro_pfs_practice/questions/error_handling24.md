---
id: intro_pfs_practice.error_handling24
type: code
title: Raising a clear error when confidence is above 1
teaches: error_handling
requires: functions_intermed
---
A robot's vision system should refuse a confidence score that isn't physically possible. Define a function named `validate_confidence` that takes one
parameter, `score`: if `score` is above 1, `raise` a
`ValueError` with the message `"confidence score cannot exceed 1"`; otherwise return
`score`. Using a `try`/`except` block, call `validate_confidence(1.3)`;
if a `ValueError` is raised, print its message instead of
letting the program crash.

```starter
# your code here
```

```expected
confidence score cannot exceed 1
```

```solution
def validate_confidence(score):
    if score > 1:
        raise ValueError("confidence score cannot exceed 1")
    return score


try:
    validate_confidence(1.3)
except ValueError as e:
    print(e)
```
