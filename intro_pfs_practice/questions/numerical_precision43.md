---
id: intro_pfs_practice.numerical_precision43
type: mc
title: Predicting whether isclose treats two nearly-identical mass readings as equal
teaches: numerical_precision
requires: numeric_types, arithmetic, modules_imports
choices:
  - Error
  - False
  - It depends on the machine
  - True
answer: d
---
Without running any code, what does the following program print?

```
import numpy as np

print(np.isclose(3.0, 3.0000001))
```
