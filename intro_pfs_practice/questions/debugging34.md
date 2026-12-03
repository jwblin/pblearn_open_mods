---
id: intro_pfs_practice.debugging34
type: mc
title: Placing a print statement to narrow down a two-step seismic magnitude calculation
teaches: debugging
requires: functions_intermed
choices:
  - Print converted right after the call to convert_amplitude()
  - Print magnitude in place of the final print
  - Add a comment above convert_amplitude() explaining what it should do
  - Print raw_amplitude before calling convert_amplitude()
answer: a
---
A two-step calculation first converts a seismic amplitude, then applies a distance correction, and the final printed result is wrong:

```
converted = convert_amplitude(raw_amplitude)
magnitude = apply_correction(converted, distance)
print(magnitude)
```

You already know, from a hand-worked example, exactly what `convert_amplitude(raw_amplitude)` is supposed to produce. Which single change narrows down whether the bug is in the first step or the second step the fastest?
