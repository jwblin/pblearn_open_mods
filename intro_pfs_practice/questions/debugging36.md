---
id: intro_pfs_practice.debugging36
type: mc
title: Placing a print statement to narrow down a two-step velocity calculation
teaches: debugging
requires: functions_intermed
choices:
  - Add a comment above convert_to_distance() explaining what it should do
  - Print velocity in place of the final print
  - Print raw_count before calling convert_to_distance()
  - Print distance right after the call to convert_to_distance()
answer: d
---
A two-step calculation first converts a raw sensor count into a distance, then divides by elapsed time to get a velocity, and the final printed result is wrong:

```
distance = convert_to_distance(raw_count)
velocity = distance / elapsed_time
print(velocity)
```

You already know, from a hand-worked example, exactly what `convert_to_distance(raw_count)` is supposed to produce. Which single change narrows down whether the bug is in the first step or the second step the fastest?
