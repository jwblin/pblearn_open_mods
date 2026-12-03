---
id: intro_pfs_practice.input50
type: mc
title: Predicting what happens when concatenating input without converting it again
teaches: input
requires: variables, type_conversion
choices:
  - Error
  - "Depth: 3.03.0"
  - "Depth: 6.0"
  - "Depth: 3.0"
answer: b
---

Without running any code, what does the following program print,
if the user types `3.0` at the prompt?

```
depth_text = input()
print("Depth: " + depth_text + depth_text)
```
