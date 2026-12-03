---
id: intro_pfs_practice.input_validation11
type: code
title: Rejecting a soil organic-matter reading outside its only possible range
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A soil-testing lab should refuse an organic-matter reading that falls outside the only range a percentage can ever actually take. Define a function named `validate_organic_matter` that takes one
parameter, `percent`: if `percent` is below `0` or above
`100`, `raise` a `ValueError` with the message `"organic matter must be between 0 and 100"`;
otherwise return `percent`. Using a `try`/`except` block,
call `validate_organic_matter(120)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
organic matter must be between 0 and 100
```

```solution
def validate_organic_matter(percent):
    if percent < 0 or percent > 100:
        raise ValueError("organic matter must be between 0 and 100")
    return percent


try:
    validate_organic_matter(120)
except ValueError as e:
    print(e)
```
