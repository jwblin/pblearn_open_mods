---
id: intro_pfs_practice.input_validation9
type: code
title: Rejecting a frequency outside the FM broadcast band
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A radio-tuning tool should refuse a frequency that falls outside the FM broadcast band. Define a function named `validate_fm_frequency` that takes one
parameter, `mhz`: if `mhz` is below `88` or above
`108`, `raise` a `ValueError` with the message `"frequency outside FM broadcast band"`;
otherwise return `mhz`. Using a `try`/`except` block,
call `validate_fm_frequency(150)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
frequency outside FM broadcast band
```

```solution
def validate_fm_frequency(mhz):
    if mhz < 88 or mhz > 108:
        raise ValueError("frequency outside FM broadcast band")
    return mhz


try:
    validate_fm_frequency(150)
except ValueError as e:
    print(e)
```
