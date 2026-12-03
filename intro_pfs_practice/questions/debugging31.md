---
id: intro_pfs_practice.debugging31
type: mc
title: Knowing print is required to see a computed signal-to-noise ratio
teaches: debugging
requires: functions_intermed
choices:
  - return snr
  - snr
  - display(snr)
  - print(snr)
answer: d
---
An electronics script computes a signal-to-noise ratio and you want to check it right after it's computed, before looking anywhere else.

```
def compute_snr(signal, noise):
    snr = signal / noise
    # <-- insert something here to check snr
    scaled = snr * 10
    return scaled
```

Which of the following, inserted at that point, will actually display the value of `snr` when this file is run as a script (not typed interactively at a Python prompt)?
