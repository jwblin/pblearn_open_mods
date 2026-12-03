---
id: intro_pfs_practice.numerical_precision42
type: mc
title: Predicting whether isclose treats two distinct voltage readings as equal
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
choices:
  - True
  - It depends on the machine
  - False
  - Error
answer: c
---
Without running any code, what does the following program print?

```
import numpy as np

print(np.isclose(8.0, 8.1))
```
