---
id: intro_pfs_practice.debugging27
type: mc
title: Knowing print is required to see a reaction yield
teaches: debugging
requires: functions_intermed
choices:
  - yield_percent
  - print(yield_percent)
  - return yield_percent
  - display(yield_percent)
answer: b
---
A chemistry script computes a reaction's percent yield and you want to check it right after it's computed, before looking anywhere else.

```
def compute_yield(actual, theoretical):
    yield_percent = actual / theoretical * 100
    # <-- insert something here to check yield_percent
    rounded = round(yield_percent, 1) + 1
    return rounded
```

Which of the following, inserted at that point, will actually display the value of `yield_percent` when this file is run as a script (not typed interactively at a Python prompt)?
