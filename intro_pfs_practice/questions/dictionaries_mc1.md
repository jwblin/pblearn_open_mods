---
id: intro_pfs_practice.dictionaries_mc1
type: mc
title: Predicting what .get() returns for a missing key
teaches: dictionaries
requires: lists
choices:
  - 2
  - None
  - A KeyError is raised
  - 30
answer: a
---
Without running any code, what does the following program print?

Given `readings = {'S5': 30, 'S4': 25}`, what is the value of `readings.get("S1")` with a default of `2`? ```
readings = {'S5': 30, 'S4': 25}
print(readings.get("S1", 2))
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
