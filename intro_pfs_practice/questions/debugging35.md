---
id: intro_pfs_practice.debugging35
type: mc
title: Placing a print statement to narrow down a two-step pressure calculation
teaches: debugging
requires: functions_intermed
choices:
  - Print converted right after the call to convert_pressure()
  - Print raw_reading before calling convert_pressure()
  - Add a comment above convert_pressure() explaining what it should do
  - Print corrected in place of the final print
answer: a
---
A two-step calculation first converts a raw pressure reading, then corrects it for altitude, and the final printed result is wrong:

```
converted = convert_pressure(raw_reading)
corrected = correct_for_altitude(converted, altitude)
print(corrected)
```

You already know, from a hand-worked example, exactly what `convert_pressure(raw_reading)` is supposed to produce. Which single change narrows down whether the bug is in the first step or the second step the fastest?
