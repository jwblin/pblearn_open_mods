---
id: intro_pfs_practice.numerical_precision44
type: mc
title: Predicting whether isclose treats two distinct depth readings as equal
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
choices:
  - False
  - Error
  - True
  - It depends on the machine
answer: a
---
Without running any code, what does the following program print?

```
import numpy as np

print(np.isclose(15.0, 15.4))
```
