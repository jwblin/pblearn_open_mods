---
id: intro_pfs_practice.input_validation22
type: code
title: Rejecting a UV index outside its only possible range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A weather app should refuse a UV-index reading that falls outside the only range the UV index can ever actually take. Define a function named `validate_uv_index` that takes one
parameter, `index`: if `index` is below `0` or above
`11`, `raise` a `ValueError` with the message `"UV index must be between 0 and 11"`;
otherwise return `index`. Using a `try`/`except` block,
call `validate_uv_index(15)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
UV index must be between 0 and 11
```

```solution
def validate_uv_index(index):
    if index < 0 or index > 11:
        raise ValueError("UV index must be between 0 and 11")
    return index


try:
    validate_uv_index(15)
except ValueError as e:
    print(e)
```
