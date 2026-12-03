---
id: intro_pfs_practice.debugging32
type: mc
title: Placing a print statement to narrow down a two-step unit conversion
teaches: debugging
requires: functions_intermed
choices:
  - Print raw_length before calling convert()
  - Print converted right after the call to convert()
  - Print scale(converted) in place of the final print
  - Add a comment above convert() explaining what it should do
answer: b
---
A two-step calculation first converts a raw length, then scales it, and the final printed result is wrong:

```
converted = convert(raw_length)
scaled = scale(converted)
print(scaled)
```

You already know, from a hand-worked example, exactly what `convert(raw_length)` is supposed to produce. Which single change narrows down whether the bug is in the first step or the second step the fastest?
