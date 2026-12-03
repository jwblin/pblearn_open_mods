---
id: intro_pfs_practice.dictionaries_mc5
type: mc
title: Predicting what .get() returns for a missing key
teaches: dictionaries
requires: lists
choices:
  - 4
  - None
  - A KeyError is raised
  - 20
answer: a
---
Without running any code, what does the following program print?

Given `readings = {'S3': 20, 'S2': 2}`, what is the value of `readings.get("S1")` with a default of `4`? ```
readings = {'S3': 20, 'S2': 2}
print(readings.get("S1", 4))
```

```learn_more
For more information on dictionaries, see Section 14.2.5 in Lin et
al. (2022), *An Introduction to Python Programming for Scientists
and Engineers.*
```
