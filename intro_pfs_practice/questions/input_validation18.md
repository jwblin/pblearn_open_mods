---
id: intro_pfs_practice.input_validation18
type: code
title: Rejecting a soil compaction density outside anything plausible
teaches: input_validation
requires: error_handling, conditionals, booleans_operators
---
A construction-site tool should refuse a soil-compaction density reading that isn't physically plausible. Define a function named `validate_compaction` that takes one
parameter, `kg_m3`: if `kg_m3` is below `1000` or above
`2000`, `raise` a `ValueError` with the message `"compaction density out of plausible range"`;
otherwise return `kg_m3`. Using a `try`/`except` block,
call `validate_compaction(3000)`; if a `ValueError` is raised, print its
message.

```starter
# your code here
```

```expected
compaction density out of plausible range
```

```solution
def validate_compaction(kg_m3):
    if kg_m3 < 1000 or kg_m3 > 2000:
        raise ValueError("compaction density out of plausible range")
    return kg_m3


try:
    validate_compaction(3000)
except ValueError as e:
    print(e)
```
