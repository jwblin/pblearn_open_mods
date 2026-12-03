---
id: intro_pfs_practice.debugging33
type: mc
title: Placing a print statement to narrow down a two-step dosage calculation
teaches: debugging
requires: functions_intermed
choices:
  - Print weight before calling compute_base()
  - Add a comment above compute_base() explaining what it should do
  - Print base_dose right after the call to compute_base()
  - Print adjust(base_dose, weight) in place of the final print
answer: c
---
A two-step calculation first computes a patient's base dosage, then adjusts it for body weight, and the final printed result is wrong:

```
base_dose = compute_base(weight)
adjusted_dose = adjust(base_dose, weight)
print(adjusted_dose)
```

You already know, from a hand-worked example, exactly what `compute_base(weight)` is supposed to produce. Which single change narrows down whether the bug is in the first step or the second step the fastest?
