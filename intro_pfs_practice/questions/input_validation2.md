---
id: intro_pfs_practice.input_validation2
type: code
title: Rejecting a relative humidity outside its only possible range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A weather station should refuse a relative-humidity reading that falls outside the only range humidity can ever actually take. Define a function named `validate_humidity` that takes one
parameter, `percent`: if `percent` is below `0` or above
`100`, `raise` a `ValueError` with the message `"humidity must be between 0 and 100"`;
otherwise return `percent`. Using a `try`/`except` block,
call `validate_humidity(150)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
humidity must be between 0 and 100
```

```solution
def validate_humidity(percent):
    if percent < 0 or percent > 100:
        raise ValueError("humidity must be between 0 and 100")
    return percent


try:
    validate_humidity(150)
except ValueError as e:
    print(e)
```
