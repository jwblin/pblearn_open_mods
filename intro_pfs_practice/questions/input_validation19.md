---
id: intro_pfs_practice.input_validation19
type: code
title: Rejecting a battery state of charge outside its only possible range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A battery-management tool should refuse a state-of-charge reading that falls outside the only range a percentage can ever actually take. Define a function named `validate_soc` that takes one
parameter, `percent`: if `percent` is below `0` or above
`100`, `raise` a `ValueError` with the message `"state of charge must be between 0 and 100"`;
otherwise return `percent`. Using a `try`/`except` block,
call `validate_soc(-10)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
state of charge must be between 0 and 100
```

```solution
def validate_soc(percent):
    if percent < 0 or percent > 100:
        raise ValueError("state of charge must be between 0 and 100")
    return percent


try:
    validate_soc(-10)
except ValueError as e:
    print(e)
```
