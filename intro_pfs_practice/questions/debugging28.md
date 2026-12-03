---
id: intro_pfs_practice.debugging28
type: mc
title: Knowing print is required to see a running vote tally
teaches: debugging
requires: functions_intermed
choices:
  - print(tally)
  - return tally
  - display(tally)
  - tally
answer: a
---
A tabulation script keeps a running vote tally and you want to check it right after the loop finishes, before looking anywhere else.

```
def count_votes(ballots):
    tally = 0
    for b in ballots:
        tally += b
    # <-- insert something here to check tally
    adjusted = tally - 1
    return adjusted
```

Which of the following, inserted at that point, will actually display the value of `tally` when this file is run as a script (not typed interactively at a Python prompt)?
