---
id: intro_pfs_practice.type_conversion13
type: code
title: Building a label from a trial number
teaches: type_conversion
requires: numeric_types, strings
---

A trial's number is `9`. Assign `trial_number` the value `9`.
Convert it to a string and concatenate it after the text
`'Trial #'` to build `label`, then print `label`.

```starter
# your code here
```

```expected
Trial #9
```

```tests
assert trial_number == 9
assert label == "Trial #9"
```

```solution
trial_number = 9
label = "Trial #" + str(trial_number)
print(label)
```
